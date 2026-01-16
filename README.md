## Day 1

### 1.使用 android ndk 编译 ffmpeg,并集成到项目中(单个so 的形式，命名为libffmpeg.so

编译方法：将所有库编译成.a静态库 然后链接成so动态库 

编译结果：屏幕截图

### 2.编写队列代码，并自行验证正确性

####  线程安全队列实现

```cpp
// SafeQueue.h - 模板化线程安全队列
template <typename T>
class SafeQueue {
private:
    std::queue<T> m_queue;                    // STL队列容器
    mutable std::mutex m_mutex;               // 互斥锁保护队列
    std::condition_variable m_cond;           // 条件变量实现阻塞等待
    bool m_abort = false;                     // 中止标志

public:
    // 向队列添加元素 - 生产者线程调用  
    void push(const T& item) {
        std::lock_guard<std::mutex> lock(m_mutex);
        if (!m_abort) {
            m_queue.push(item);
            m_cond.notify_one();              // 唤醒一个等待的消费者
        }
    }

    // 从队列取出元素 - 消费者线程调用，支持阻塞等待
    bool pop(T& item) {
        std::unique_lock<std::mutex> lock(m_mutex);
        // 等待条件：队列非空 或 被中止
        m_cond.wait(lock, [this]() { 
            return !m_queue.empty() || m_abort; 
        });

        if (m_abort) return false;
        if (m_queue.empty()) return false;

        item = m_queue.front();
        m_queue.pop();
        return true;
    }

    // 非阻塞取出 - 立即返回，不等待
    bool try_pop(T& item) {
        std::lock_guard<std::mutex> lock(m_mutex);
        if (m_queue.empty() || m_abort) return false;
        
        item = m_queue.front();
        m_queue.pop();
        return true;
    }

    // 中止队列操作，唤醒所有等待线程
    void abort() {
        std::lock_guard<std::mutex> lock(m_mutex);
        m_abort = true;
        m_cond.notify_all();
    }
};
```

#### 数据结构定义

```cpp
// VideoPacket.h - 视频包封装
struct VideoPacket {
    AVPacket* pkt;    // FFmpeg原始包
    double pts;       // 显示时间戳(秒)
    
    VideoPacket() : pkt(nullptr), pts(0) {}
};

// VideoFrame.h - 解码后视频帧
struct VideoFrame {
    AVFrame* frame;   // FFmpeg解码帧
    double pts;       // 显示时间戳(秒)
    
    VideoFrame() : frame(nullptr), pts(0) {}
};
```

#### 队列使用

```cpp
// PlayerCore.h - 4个队列管理音视频数据流
class PlayerCore {
private:
    SafeQueue<VideoPacket> mVideoPacketQueue;  // 视频包队列
    SafeQueue<VideoFrame>  mVideoFrameQueue;   // 视频帧队列  
    SafeQueue<AudioPacket> mAudioPacketQueue;  // 音频包队列
    SafeQueue<AudioFrame>  mAudioFrameQueue;   // 音频帧队列
};

// 解封装线程向包队列写入
VideoPacket videoPkt;
videoPkt.pkt = av_packet_clone(pkt);
videoPkt.pts = pkt->pts * av_q2d(mVideoStream->time_base);
mVideoPacketQueue.push(videoPkt);

// 解码线程从包队列读取
VideoPacket videoPkt;  
if (mVideoPacketQueue.pop(videoPkt)) {
    // 进行解码处理...
}
```

在队列模板的定义中要增加显示的模板实例化

```
template class SafeQueue<VideoPacket>;
template class SafeQueue<VideoFrame>;
template class SafeQueue<AudioPacket>;
template class SafeQueue<AudioFrame>;
```

编译器在同一个编译单元中同时看到模板声明和实现时，才能生成具体类型的代码。

**线程安全**：mutex + condition_variable保证多线程访问安全

**阻塞等待**：pop()支持无数据时阻塞，避免CPU空转

**优雅退出**：abort()机制确保线程能正常退出

**模板设计**：支持不同数据类型复用



### 3.将视频解码成视频帧(YUV)

#### 视频解码模块

#### 解码线程

```cpp
void PlayerCore::videoDecodeThread() {
    LOGI(LOG_TAG, "Video decode thread started");

    AVFrame* frame = av_frame_alloc();
    if (!frame) {
        LOGE(LOG_TAG, "Failed to allocate video frame");
        return;
    }

    while (mIsRunning) {
        // 1. 状态检查 - 暂停时等待
        if (mIsPaused) {
            std::unique_lock<std::mutex> lock(mMutex);
            mCond.wait_for(lock, std::chrono::milliseconds(100));
            continue;
        }

        // 2. Seek期间跳过解码
        if (mIsSeeking) {
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
            continue;
        }

        // 3. 队列满时限流 - 防止内存无限增长
        if (mVideoFrameQueue.size() >= 25) {
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
            continue;
        }

        // 4. 从包队列获取待解码数据
        VideoPacket videoPkt;
        if (!mVideoPacketQueue.pop(videoPkt)) {
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
            continue;
        }

        if (!videoPkt.pkt) continue;

        // 5. FFmpeg解码
        // 第一步：发送压缩包到解码器
        int ret = avcodec_send_packet(mVideoCodecCtx, videoPkt.pkt);
        if (ret < 0) {
            LOGE(LOG_TAG, "Video avcodec_send_packet failed: %d", ret);
            av_packet_free(&videoPkt.pkt);
            continue;
        }

        // 第二步：循环接收解码帧（一个包可能产生多帧）
        while (ret >= 0 && mIsRunning) {
            ret = avcodec_receive_frame(mVideoCodecCtx, frame);
            if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF) {
                break; // 需要更多数据或结束
            } else if (ret < 0) {
                LOGE(LOG_TAG, "Video avcodec_receive_frame failed: %d", ret);
                break;
            }

            // 6. 创建视频帧对象并计算时间戳
            VideoFrame videoFrame;
            videoFrame.frame = av_frame_clone(frame);  // 深拷贝帧数据
            if (!videoFrame.frame) {
                LOGE(LOG_TAG, "Failed to clone video frame");
                continue;
            }

            // 时间戳优先级：pts > dts > 包时间戳
            if (frame->pts != AV_NOPTS_VALUE) {
                videoFrame.pts = frame->pts * av_q2d(mVideoStream->time_base);
            } else if (frame->pkt_dts != AV_NOPTS_VALUE) {
                videoFrame.pts = frame->pkt_dts * av_q2d(mVideoStream->time_base);
            } else {
                videoFrame.pts = videoPkt.pts;
            }

            // 7. 将解码帧加入渲染队列
            mVideoFrameQueue.push(videoFrame);
            
            LOGV(LOG_TAG, "Video frame decoded: pts=%.3f, size=%dx%d, queue_size=%zu",
                 videoFrame.pts, frame->width, frame->height, mVideoFrameQueue.size());
        }

        av_packet_free(&videoPkt.pkt);
    }

    av_frame_free(&frame);
    LOGI(LOG_TAG, "Video decode thread exited");
}
```

#### 解码器初始化

```cpp
// PlayerCore::open() 中的视频解码器初始化
int PlayerCore::open(const char* url, ANativeWindow* window) {
    // 查找视频流
    mVideoStreamIndex = av_find_best_stream(mFormatCtx, AVMEDIA_TYPE_VIDEO, -1, -1, nullptr, 0);
    if (mVideoStreamIndex >= 0) {
        mVideoStream = mFormatCtx->streams[mVideoStreamIndex];
        
        // 查找对应解码器
        const AVCodec* videoCodec = avcodec_find_decoder(mVideoStream->codecpar->codec_id);
        if (!videoCodec) {
            LOGE(LOG_TAG, "Video decoder not found for codec ID %d", 
                 mVideoStream->codecpar->codec_id);
            return -1;
        }

        // 分配解码器上下文
        mVideoCodecCtx = avcodec_alloc_context3(videoCodec);
        
        // 复制流参数到解码器
        ret = avcodec_parameters_to_context(mVideoCodecCtx, mVideoStream->codecpar);
        
        // 打开解码器
        ret = avcodec_open2(mVideoCodecCtx, videoCodec, nullptr);
        
        LOGI(LOG_TAG, "Video codec opened: %s, %dx%d, fps: %.2f",
             videoCodec->name, mVideoCodecCtx->width, mVideoCodecCtx->height,
             av_q2d(mVideoStream->avg_frame_rate));
    }
}
```

**异步解码**：独立线程避免阻塞主线程

**队列缓冲**：25帧缓冲平衡内存与流畅度

**时间戳处理**：支持多种时间戳来源确保同步准确性

**错误处理**：完善的异常处理保证解码器稳定运行





## 

### 需要使用三个线程，使用编写的队列，实现视频播放，

### 1.实现android下使用opengles显示视频帧模块，可以正常看到画面，无花屏等情况

#### OpenGLES视频渲染

#### EGL环境初始化

```cpp
int GLRender::initEGL() {
    // 1. 获取EGL显示连接
    mEGLDisplay = eglGetDisplay(EGL_DEFAULT_DISPLAY);
    if (mEGLDisplay == EGL_NO_DISPLAY) {
        LOGE(LOG_TAG, "eglGetDisplay failed: 0x%x", eglGetError());
        return -1;
    }

    // 2. 初始化EGL
    EGLint major, minor;
    if (!eglInitialize(mEGLDisplay, &major, &minor)) {
        LOGE(LOG_TAG, "eglInitialize failed: 0x%x", eglGetError());
        return -1;
    }

    // 3. 配置帧缓冲 - 支持OpenGL ES 3.0
    EGLConfig config;
    EGLint numConfigs;
    EGLint configAttribs[] = {
        EGL_RENDERABLE_TYPE, EGL_OPENGL_ES3_BIT,    // OpenGL ES 3.0支持
        EGL_SURFACE_TYPE, EGL_WINDOW_BIT,           // 窗口渲染
        EGL_RED_SIZE, 8,                            // 8位红色通道
        EGL_GREEN_SIZE, 8,                          // 8位绿色通道  
        EGL_BLUE_SIZE, 8,                           // 8位蓝色通道
        EGL_ALPHA_SIZE, 8,                          // 8位alpha通道
        EGL_DEPTH_SIZE, 0,                          // 不需要深度缓冲
        EGL_STENCIL_SIZE, 0,                        // 不需要模板缓冲
        EGL_NONE
    };

    eglChooseConfig(mEGLDisplay, configAttribs, &config, 1, &numConfigs);

    // 4. 创建窗口表面
    mEGLSurface = eglCreateWindowSurface(mEGLDisplay, config, mWindow, nullptr);

    // 5. 创建OpenGL ES 3.0上下文
    EGLint contextAttribs[] = {
        EGL_CONTEXT_CLIENT_VERSION, 3,
        EGL_NONE
    };
    mEGLContext = eglCreateContext(mEGLDisplay, config, EGL_NO_CONTEXT, contextAttribs);

    // 6. 绑定上下文
    eglMakeCurrent(mEGLDisplay, mEGLSurface, mEGLSurface, mEGLContext);
    
    return 0;
}
```

#### YUV420P着色器程序

```cpp
// 顶点着色器 - 处理顶点位置和纹理坐标
static const char* VERTEX_SHADER = R"(
    #version 300 es
    layout (location = 0) in vec3 aPosition;   // 顶点坐标输入
    layout (location = 1) in vec2 aTexCoord;   // 纹理坐标输入
    out vec2 vTexCoord;                        // 传递给片段着色器

    void main() {
        gl_Position = vec4(aPosition, 1.0);    // 顶点位置
        vTexCoord = aTexCoord;                 // 纹理坐标传递
    }
)";

// 片段着色器 - YUV到RGB颜色空间转换
static const char* FRAGMENT_SHADER = R"(
    #version 300 es
    precision mediump float;
    in vec2 vTexCoord;                         // 从顶点着色器接收纹理坐标
    out vec4 FragColor;                        // 最终颜色输出

    uniform sampler2D yTexture;                // Y分量纹理(亮度)
    uniform sampler2D uTexture;                // U分量纹理(色度)
    uniform sampler2D vTexture;                // V分量纹理(色度)

    void main() {
        // 采样YUV三个分量
        float y = texture(yTexture, vTexCoord).r;
        float u = texture(uTexture, vTexCoord).r - 0.5;  // 色度偏移
        float v = texture(vTexture, vTexCoord).r - 0.5;

        // BT.601标准YUV到RGB转换矩阵
        float r = y + 1.402 * v;
        float g = y - 0.344136 * u - 0.714136 * v;
        float b = y + 1.772 * u;

        // 颜色分量限制到[0,1]范围
        FragColor = vec4(clamp(r,0.0,1.0), clamp(g,0.0,1.0), clamp(b,0.0,1.0), 1.0);
    }
)";
```

#### 纹理创建与更新

```cpp
void GLRender::createTextures() {
    // 删除旧纹理
    if (mTextures[0] != 0) {
        glDeleteTextures(3, mTextures);
        memset(mTextures, 0, sizeof(mTextures));
    }

    // 创建3个纹理对象（Y/U/V）
    glGenTextures(3, mTextures);

    // Y纹理配置 - 全分辨率
    glBindTexture(GL_TEXTURE_2D, mTextures[0]);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_EDGE);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_EDGE);
    glTexImage2D(GL_TEXTURE_2D, 0, GL_LUMINANCE, mVideoWidth, mVideoHeight, 0,
                 GL_LUMINANCE, GL_UNSIGNED_BYTE, nullptr);

    // U纹理配置 - 1/4分辨率（色度采样）
    glBindTexture(GL_TEXTURE_2D, mTextures[1]);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_EDGE);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_EDGE);
    glTexImage2D(GL_TEXTURE_2D, 0, GL_LUMINANCE, mVideoWidth/2, mVideoHeight/2, 0,
                 GL_LUMINANCE, GL_UNSIGNED_BYTE, nullptr);

    // V纹理配置 - 1/4分辨率（色度采样）
    glBindTexture(GL_TEXTURE_2D, mTextures[2]);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_EDGE);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_EDGE);
    glTexImage2D(GL_TEXTURE_2D, 0, GL_LUMINANCE, mVideoWidth/2, mVideoHeight/2, 0,
                 GL_LUMINANCE, GL_UNSIGNED_BYTE, nullptr);
}

// 更新纹理数据
void GLRender::updateTexture(AVFrame* frame) {
    // 更新Y分量纹理
    glBindTexture(GL_TEXTURE_2D, mTextures[0]);
    glTexSubImage2D(GL_TEXTURE_2D, 0, 0, 0, mVideoWidth, mVideoHeight,
                    GL_LUMINANCE, GL_UNSIGNED_BYTE, frame->data[0]);

    // 更新U分量纹理  
    glBindTexture(GL_TEXTURE_2D, mTextures[1]);
    glTexSubImage2D(GL_TEXTURE_2D, 0, 0, 0, mVideoWidth/2, mVideoHeight/2,
                    GL_LUMINANCE, GL_UNSIGNED_BYTE, frame->data[1]);

    // 更新V分量纹理
    glBindTexture(GL_TEXTURE_2D, mTextures[2]);
    glTexSubImage2D(GL_TEXTURE_2D, 0, 0, 0, mVideoWidth/2, mVideoHeight/2,
                    GL_LUMINANCE, GL_UNSIGNED_BYTE, frame->data[2]);
}
```

#### 渲染主循环

```cpp
void GLRender::render(AVFrame* frame) {
    std::unique_lock<std::mutex> lock(mMutex);

    // 绑定EGL上下文
    eglMakeCurrent(mEGLDisplay, mEGLSurface, mEGLSurface, mEGLContext);

    // 视频尺寸变化时重建纹理
    if (mVideoWidth != frame->width || mVideoHeight != frame->height) {
        mVideoWidth = frame->width;
        mVideoHeight = frame->height;
        createTextures();
    }

    // 清除帧缓冲
    glClearColor(0.0f, 0.0f, 0.0f, 1.0f);
    glClear(GL_COLOR_BUFFER_BIT);

    // 更新YUV纹理数据
    updateTexture(frame);

    // 激活着色器程序
    glUseProgram(mProgram);

    // 绑定YUV纹理到不同纹理单元
    glActiveTexture(GL_TEXTURE0);
    glBindTexture(GL_TEXTURE_2D, mTextures[0]);
    glUniform1i(glGetUniformLocation(mProgram, "yTexture"), 0);

    glActiveTexture(GL_TEXTURE1);
    glBindTexture(GL_TEXTURE_2D, mTextures[1]);
    glUniform1i(glGetUniformLocation(mProgram, "uTexture"), 1);

    glActiveTexture(GL_TEXTURE2);
    glBindTexture(GL_TEXTURE_2D, mTextures[2]);
    glUniform1i(glGetUniformLocation(mProgram, "vTexture"), 2);

    // 绘制全屏四边形
    glBindVertexArray(g_VAO);
    glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, 0);

    // 交换前后缓冲区显示画面
    eglSwapBuffers(mEGLDisplay, mEGLSurface);
}
```

- **硬件加速**：GPU并行处理YUV转RGB提升性能

- **零拷贝优化**：直接使用FFmpeg解码缓冲区避免内存拷贝

- **多纹理技术**：分离YUV三分量支持4:2:0采样格式

- **线程安全**：mutex保护EGL上下文多线程访问

  

### 2.播放器支持播放暂停

### 3.播放器支持拖动，可以正常跳转，无花屏情况

#### 播放启动

```cpp
void PlayerCore::start() {
    if (mIsRunning) {
        LOGW(LOG_TAG, "Player already running");
        return;
    }

    LOGI(LOG_TAG, "Starting player");

    // 1. 设置运行状态
    mIsRunning = true;
    mIsPaused = false;
    mIsSeeking = false;

    // 2. 启动音频渲染器
    if (mHasAudio && mAudioRenderer) {
        int ret = mAudioRenderer->start();
        if (ret < 0) {
            LOGE(LOG_TAG, "Failed to start audio renderer");
        }
    }

    // 3. 启动4个工作线程
    mDemuxThread = std::thread(&PlayerCore::demuxThread, this);
    
    if (mHasVideo) {
        mVideoDecodeThread = std::thread(&PlayerCore::videoDecodeThread, this);
    }
    
    if (mHasAudio) {
        mAudioDecodeThread = std::thread(&PlayerCore::audioDecodeThread, this);
    }
    
    mRenderThread = std::thread(&PlayerCore::renderThread, this);

    LOGI(LOG_TAG, "All threads started successfully");
}
```

#### 暂停

```cpp
void PlayerCore::pause(bool pause) {
    std::unique_lock<std::mutex> lock(mMutex);

    if (!mIsRunning) {
        LOGW(LOG_TAG, "Player not running, cannot pause/resume");
        return;
    }

    mIsPaused = pause;

    // 控制渲染器暂停状态
    if (mVideoRenderer) {
        mVideoRenderer->pause(pause);
    }

    if (mAudioRenderer) {
        mAudioRenderer->pause(pause);
    }

    // 唤醒所有等待的线程
    mCond.notify_all();
    
    LOGI(LOG_TAG, "Player %s", pause ? "paused" : "resumed");
}

// 线程中的暂停检查机制
void PlayerCore::videoDecodeThread() {
    while (mIsRunning) {
        // 暂停状态检查
        if (mIsPaused) {
            std::unique_lock<std::mutex> lock(mMutex);
            mCond.wait_for(lock, std::chrono::milliseconds(100));
            continue;  // 跳过解码，重新检查状态
        }
        
        // 继续解码处理...
    }
}
```

#### 拖动(Seek)

```cpp
void PlayerCore::seek(double position) {
    if (!mFormatCtx || position < 0 || position > 1.0) {
        LOGE(LOG_TAG, "Invalid seek position: %.3f", position);
        return;
    }

    double seekTime = position * mDuration;  // 转换为绝对时间
    LOGI(LOG_TAG, "Seeking to position %.3f (%.2f seconds)", position, seekTime);

    std::unique_lock<std::mutex> lock(mMutex);
    
    // 1. 设置Seek状态，暂停所有处理线程
    mIsSeeking = true;

    // 2. 清除所有队列中的旧数据
    clearQueues();

    // 3. 刷新解码器内部缓冲区
    if (mVideoCodecCtx) {
        avcodec_flush_buffers(mVideoCodecCtx);
    }
    if (mAudioCodecCtx) {
        avcodec_flush_buffers(mAudioCodecCtx);
    }

    // 4. 刷新音频渲染器
    if (mAudioRenderer) {
        mAudioRenderer->flush();
    }

    // 5. 执行文件级别的seek操作
    int64_t seekTarget = seekTime * AV_TIME_BASE;  // 转换为FFmpeg时间基
    int ret = avformat_seek_file(mFormatCtx, -1, INT64_MIN, seekTarget, INT64_MAX, 0);
    if (ret < 0) {
        LOGE(LOG_TAG, "avformat_seek_file failed: %d", ret);
    }

    // 6. 更新播放时钟
    mCurrentPosition = seekTime;
    mAudioClock = seekTime;
    mVideoClock = seekTime;

    // 7. 恢复处理状态
    mIsSeeking = false;
    mCond.notify_all();  // 唤醒所有等待线程

    LOGI(LOG_TAG, "Seek completed");
}

// 队列清理函数
void PlayerCore::clearQueues() {
    // 清空视频包队列并释放AVPacket
    VideoPacket videoPkt;
    while (mVideoPacketQueue.try_pop(videoPkt)) {
        if (videoPkt.pkt) {
            av_packet_free(&videoPkt.pkt);
        }
    }

    // 清空视频帧队列并释放AVFrame
    VideoFrame videoFrame;
    while (mVideoFrameQueue.try_pop(videoFrame)) {
        if (videoFrame.frame) {
            av_frame_free(&videoFrame.frame);
        }
    }

    // 音频队列同样处理...
}
```

#### Java层接口封装

```java
// Player.java - 提供给UI层的播放控制接口
public void start() {
    new Thread(() -> {
        int result = nativePlay(fileUri, mSurface, nativeContext);
        mainHandler.post(() -> {
            if (result == 0) {
                mState = PlayerState.Playing;
                duration = nativeGetDuration(nativeContext);
            } else {
                mState = PlayerState.Error;
            }
        });
    }).start();
}

public void pause(boolean pause) {
    new Thread(() -> {
        nativePause(pause, nativeContext);
        mainHandler.post(() -> {
            mState = pause ? PlayerState.Paused : PlayerState.Playing;
        });
    }).start();
}

public void seek(double position) {
    mState = PlayerState.Seeking;
    new Thread(() -> {
        nativeSeek(position, nativeContext);
        mainHandler.post(() -> {
            mState = PlayerState.Playing;
        });
    }).start();
}
```

- **状态机管理**：明确的播放/暂停/拖动状态转换
- **线程协调**：通过标志位和条件变量控制多线程行为
- **资源清理**：Seek时清理过期缓存数据避免显示错误
- **异步操作**：避免阻塞UI线程，提供流畅用户体验





## 

### 实现音频播放和音视频播放，需要按照要求4个线程

### 1.实现环形缓冲区

用于音频数据的生产者-消费者模式，解码线程写入PCM数据，AAudio回调线程读取数据播放。

#### 数据结构

```cpp
class RingBuffer {
private:
    uint8_t* mBuffer;                    // 缓冲区内存
    size_t mSize;                        // 缓冲区总大小
    std::atomic<size_t> mWritePos{0};    // 写指针(原子操作)
    std::atomic<size_t> mReadPos{0};     // 读指针(原子操作)
    mutable std::mutex mMutex;           // 互斥锁

public:
    explicit RingBuffer(size_t size) : mSize(size) {
        mBuffer = new uint8_t[mSize];
        memset(mBuffer, 0, mSize);       // 初始化为静音
    }
```

#### 写入操作

```cpp
size_t RingBuffer::write(const uint8_t* data, size_t length) {
    std::lock_guard<std::mutex> lock(mMutex);

    size_t writePos = mWritePos.load();
    size_t readPos = mReadPos.load();

    // 计算可用写入空间
    size_t available;
    if (writePos >= readPos) {
        // 写指针在读指针之后: |----R********W----|
        available = mSize - writePos + readPos - 1;
    } else {
        // 写指针在读指针之前: |****W----R********|
        available = readPos - writePos - 1;
    }

    if (available == 0) {
        return 0; // 缓冲区满，无法写入
    }

    size_t toWrite = std::min(length, available);

    // 处理环形写入的两种情况
    if (writePos + toWrite <= mSize) {
        // 情况1：写入数据不会越过缓冲区边界
        memcpy(mBuffer + writePos, data, toWrite);
    } else {
        // 情况2：写入数据会绕到缓冲区开头
        size_t firstPart = mSize - writePos;      // 写到结尾的部分
        size_t secondPart = toWrite - firstPart;  // 从开头写的部分

        memcpy(mBuffer + writePos, data, firstPart);
        memcpy(mBuffer, data + firstPart, secondPart);
    }

    // 更新写指针，使用模运算实现环形
    mWritePos.store((writePos + toWrite) % mSize);
    return toWrite;
}
```

#### 读取操作

```cpp
size_t RingBuffer::read(uint8_t* data, size_t length) {
    std::lock_guard<std::mutex> lock(mMutex);

    size_t writePos = mWritePos.load();
    size_t readPos = mReadPos.load();

    // 计算可读数据量
    size_t available;
    if (writePos >= readPos) {
        // 写指针在读指针之后: |----R********W----|
        available = writePos - readPos;
    } else {
        // 写指针在读指针之前: |****W----R********|
        available = mSize - readPos + writePos;
    }

    if (available == 0) {
        return 0; // 缓冲区空，无数据可读
    }

    size_t toRead = std::min(length, available);

    // 处理环形读取的两种情况
    if (readPos + toRead <= mSize) {
        // 情况1：读取数据不会越过缓冲区边界
        memcpy(data, mBuffer + readPos, toRead);
    } else {
        // 情况2：读取数据会绕到缓冲区开头
        size_t firstPart = mSize - readPos;       // 从当前位置到结尾
        size_t secondPart = toRead - firstPart;   // 从开头读取的部分

        memcpy(data, mBuffer + readPos, firstPart);
        memcpy(data + firstPart, mBuffer, secondPart);
    }

    // 更新读指针
    mReadPos.store((readPos + toRead) % mSize);
    return toRead;
}
```

#### 状态查询

```cpp
// 获取可读数据量
size_t RingBuffer::getAvailableRead() const {
    std::lock_guard<std::mutex> lock(mMutex);
    size_t writePos = mWritePos.load();
    size_t readPos = mReadPos.load();

    if (writePos >= readPos) {
        return writePos - readPos;
    } else {
        return mSize - readPos + writePos;
    }
}

// 获取可写空间
size_t RingBuffer::getAvailableWrite() const {
    std::lock_guard<std::mutex> lock(mMutex);
    size_t writePos = mWritePos.load();
    size_t readPos = mReadPos.load();

    if (writePos >= readPos) {
        return mSize - writePos + readPos - 1;
    } else {
        return readPos - writePos - 1;
    }
}

// 清空缓冲区
void RingBuffer::clear() {
    std::lock_guard<std::mutex> lock(mMutex);
    mWritePos.store(0);
    mReadPos.store(0);
}
```

### 使用

```cpp
// AudioRender.cpp - 音频渲染器中的使用
class AudioRender {
private:
    RingBuffer* mRingBuffer;  // 1MB环形缓冲区
    
public:
    AudioRender() {
        mRingBuffer = new RingBuffer(1024 * 1024);  // 1MB缓冲区
    }
    
    // 解码线程写入PCM数据
    size_t writePCM(const uint8_t* data, size_t size) {
        return mRingBuffer->write(data, size);
    }
    
    // AAudio回调线程读取数据
    static aaudio_data_callback_result_t dataCallback(/*...*/) {
        size_t bytesRead = render->mRingBuffer->read(audioData, bytesNeeded);
        // 处理读取的音频数据...
    }
};
```

- **无锁读写**：原子指针操作减少锁竞争
- **内存高效**：固定大小避免动态分配
- **低延迟**：直接内存操作，适合实时音频
- **线程安全**：支持单生产者单消费者模式





### 2.利用提供的AAudioRender播放音频(需要实现回调函数)能够正常听到声音，声音速度正常，无杂音

#### AAudio回调函数

#### 回调函数注册

```cpp
int AudioRender::configure(int32_t sampleRate, int32_t channelCount, aaudio_format_t format) {
    // 创建AAudio流构建器
    AAudioStreamBuilder* builder = nullptr;
    AAudio_createStreamBuilder(&builder);

    // 配置音频流参数
    AAudioStreamBuilder_setDirection(builder, AAUDIO_DIRECTION_OUTPUT);
    AAudioStreamBuilder_setSharingMode(builder, AAUDIO_SHARING_MODE_SHARED);
    AAudioStreamBuilder_setSampleRate(builder, sampleRate);
    AAudioStreamBuilder_setChannelCount(builder, channelCount);
    AAudioStreamBuilder_setFormat(builder, format);
    
    // 关键：设置回调函数和用户数据
    AAudioStreamBuilder_setDataCallback(builder, dataCallback, this);
    
    // 设置低延迟性能模式
    AAudioStreamBuilder_setPerformanceMode(builder, AAUDIO_PERFORMANCE_MODE_LOW_LATENCY);

    // 创建音频流
    AAudioStreamBuilder_openStream(builder, &mStream);
    AAudioStreamBuilder_delete(builder);
    
    return 0;
}
```

#### 实现

```cpp
// 静态回调函数 - AAudio在独立线程中调用
aaudio_data_callback_result_t AudioRender::dataCallback(
    AAudioStream* stream,     // AAudio流对象
    void* userData,           // 用户数据指针(AudioRender实例)
    void* audioData,          // 输出音频缓冲区
    int32_t numFrames)        // 请求的音频帧数
{
    // 1. 类型转换获取AudioRender实例
    AudioRender* render = static_cast<AudioRender*>(userData);

    // 2. 参数有效性检查
    if (!render || !audioData || numFrames <= 0) {
        return AAUDIO_CALLBACK_RESULT_STOP;
    }

    // 3. 暂停状态处理 - 输出静音
    if (render->mIsPaused || !render->mIsStarted) {
        memset(audioData, 0, numFrames * render->mChannelCount * sizeof(int16_t));
        return AAUDIO_CALLBACK_RESULT_CONTINUE;
    }

    // 4. 计算需要的PCM数据量
    size_t bytesNeeded = numFrames * render->mChannelCount * sizeof(int16_t);

    // 5. 从环形缓冲区读取音频数据
    size_t bytesRead = render->mRingBuffer->read(
        static_cast<uint8_t*>(audioData), bytesNeeded);

    // 6. 处理音频欠载(underrun) - 数据不足时填充静音
    if (bytesRead < bytesNeeded) {
        uint8_t* buffer = static_cast<uint8_t*>(audioData);
        memset(buffer + bytesRead, 0, bytesNeeded - bytesRead);

        LOGV(LOG_TAG, "Audio underrun: got %zu/%zu bytes", bytesRead, bytesNeeded);
    }

    // 7. 返回继续播放信号
    return AAUDIO_CALLBACK_RESULT_CONTINUE;
}
```

#### 音频时钟同步

```cpp
double AudioRender::getAudioClock() const {
    if (!mIsStarted || !mStream) {
        return mAudioClock.load();
    }

    // 获取AAudio流的精确时间戳
    int64_t framesRead = 0;      // 已播放的音频帧数
    int64_t timeNanos = 0;       // 对应的系统时间(纳秒)
    
    aaudio_result_t result = AAudioStream_getTimestamp(mStream, 
                                                     CLOCK_MONOTONIC, 
                                                     &framesRead, 
                                                     &timeNanos);

    if (result == AAUDIO_OK && framesRead > 0) {
        // 基于实际播放帧数计算当前时钟
        double playbackTime = (double)framesRead / mSampleRate;

        // 结合基准时钟计算准确的播放时间
        double baseClock = mAudioClock.load();
        double currentClock = baseClock + playbackTime - mBasePlaybackTime;

        return currentClock;
    }

    // 如果无法获取精确时间戳，返回存储的时钟
    return mAudioClock.load();
}

// 音频时钟更新
void AudioRender::updateAudioClock(double pts) {
    mAudioClock.store(pts);

    // 记录基准播放时间用于时钟同步
    if (mStream) {
        int64_t framesRead = 0;
        int64_t timeNanos = 0;
        aaudio_result_t result = AAudioStream_getTimestamp(mStream, 
                                                         CLOCK_MONOTONIC, 
                                                         &framesRead, 
                                                         &timeNanos);

        if (result == AAUDIO_OK) {
            mBasePlaybackTime = (double)framesRead / mSampleRate;
        }
    }
}
```

#### 音频流状态管理

```cpp
int AudioRender::start() {
    std::lock_guard<std::mutex> lock(mMutex);

    if (mIsStarted) return 0;

    if (!mStream) {
        LOGE(LOG_TAG, "Stream not configured");
        return -1;
    }

    // 启动AAudio流，开始回调
    aaudio_result_t result = AAudioStream_requestStart(mStream);
    if (result != AAUDIO_OK) {
        LOGE(LOG_TAG, "Failed to start stream: %s", AAudio_convertResultToText(result));
        return -1;
    }

    mIsStarted = true;
    mIsPaused = false;
    return 0;
}

void AudioRender::pause(bool pause) {
    std::lock_guard<std::mutex> lock(mMutex);

    if (!mIsStarted || !mStream) return;

    mIsPaused = pause;

    if (pause) {
        AAudioStream_requestPause(mStream);   // 暂停回调
    } else {
        AAudioStream_requestStart(mStream);   // 恢复回调
    }
}
```

- **实时性要求**：回调在高优先级线程执行，延迟直接影响音频质量
- **无锁设计**：使用环形缓冲区等无锁数据结构避免阻塞
- **错误处理**：欠载时填充静音保证播放连续性
- **时钟精度**：结合硬件时间戳实现高精度音视频同步



### 项目架构

```plaintext
项目根目录
└── main
    ├── assets （资源目录，存放示例媒体文件）
    ├── java （实现上层逻辑与 JNI 交互）
    │   └── com.example.androidplayer
    │       ├── MainActivity.java （应用主界面，承载播放器入口、UI 交互）
    │       └── Player.java （Java 层播放器封装，调用 JNI 接口）
    ├── cpp （C++ 代码目录，实现音视频解码、渲染等核心逻辑）
    │   ├── include （头文件目录，存放各类 .h 声明）
    │   │   ├── libavcodec （FFmpeg 编解码库头文件，依赖 FFmpeg 实现解码）
    │   │   ├── libavdevice （FFmpeg 设备交互头文件）
    │   │   ├── libavfilter （FFmpeg 滤镜处理头文件）
    │   │   ├── libavformat （FFmpeg 格式解析头文件，处理容器格式）
    │   │   ├── libavutil （FFmpeg 工具函数头文件，如内存、日志等）
    │   │   ├── libswresample （FFmpeg 音频重采样头文件）
    │   │   ├── libswscale （FFmpeg 图像缩放头文件）
    │   │   ├── ANWRender.h （ANW 渲染模块头文件，可能关联系统渲染接口）
    │   │   ├── AudioFrame.h （音频帧数据结构定义）
    │   │   ├── AudioPacket.h （音频包数据结构定义，用于解码前数据承载）
    │   │   ├── AudioRender.h （音频渲染模块头文件，负责音频输出）
    │   │   ├── GLRender.h （OpenGL 渲染模块头文件，处理视频画面渲染）
    │   │   ├── log.h （日志工具头文件，封装日志输出）
    │   │   ├── PlayerCore.h （播放器核心逻辑头文件，串联解码、渲染流程）
    │   │   ├── RingBuffer.h （环形缓冲区头文件，用于音视频数据缓冲）
    │   │   ├── SafeQueue.h （线程安全队列头文件，管理解码前后的数据队列）
    │   │   ├── VideoFrame.h （视频帧数据结构定义）
    │   │   └── VideoPacket.h （视频包数据结构定义，解码前数据承载）
    │   ├── ANWRender.cpp （ANW 渲染模块实现，对接系统渲染 API）
    │   ├── AudioRender.cpp （音频渲染实现，调用音频输出接口播放）
    │   ├── CMakeLists.txt （CMake 构建配置文件，定义编译规则、链接库等）
    │   ├── GLRender.cpp （OpenGL 渲染实现，绘制视频画面到屏幕）
    │   ├── PlayerCore.cpp （播放器核心逻辑实现，控制解码、渲染流程）
    │   ├── PlayerJNI.cpp （JNI 交互实现，桥接 Java 与 C++ 函数调用）
    │   └── VideoDecoder.cpp （视频解码实现，基于 FFmpeg 解码视频流）
    └── jniLibs （JNI 库目录，存放预编译的 Native 库）
        └── arm64-v8a （CPU 架构目录，存放对应架构的 .so 库，FFmpeg 依赖库）
```

#### 功能实现

#### 1. 视频解封装 - 音频流和视频流分离

```cpp
void PlayerCore::demuxThread() {
    AVPacket* pkt = av_packet_alloc();
    
    while (mIsRunning) {
        // 读取媒体包
        int ret = av_read_frame(mFormatCtx, pkt);
        if (ret < 0) {
            // 处理文件结束或错误
            continue;
        }

        // 根据流类型分发到不同队列
        if (mHasVideo && pkt->stream_index == mVideoStreamIndex) {
            // 视频包处理
            VideoPacket videoPkt;
            videoPkt.pkt = av_packet_clone(pkt);
            videoPkt.pts = pkt->pts * av_q2d(mVideoStream->time_base);
            mVideoPacketQueue.push(videoPkt);
        }
        else if (mHasAudio && pkt->stream_index == mAudioStreamIndex) {
            // 音频包处理
            AudioPacket audioPkt;
            audioPkt.pkt = av_packet_clone(pkt);
            audioPkt.pts = pkt->pts * av_q2d(mAudioStream->time_base);
            mAudioPacketQueue.push(audioPkt);
        }
        
        av_packet_unref(pkt);
    }
}
```

- 使用FFmpeg的`avformat_open_input()`打开媒体文件
- 通过`av_find_best_stream()`查找音视频流
- 使用`av_read_frame()`逐包读取并根据`stream_index`分流
- 采用线程安全队列`SafeQueue`进行包缓存

#### 2. 音视频解码 - 编码数据转换为原始帧

#### 视频解码线程

```cpp
void PlayerCore::videoDecodeThread() {
    AVFrame* frame = av_frame_alloc();
    
    while (mIsRunning) {
        VideoPacket videoPkt;
        if (!mVideoPacketQueue.pop(videoPkt)) continue;

        // 发送包到解码器
        int ret = avcodec_send_packet(mVideoCodecCtx, videoPkt.pkt);
        
        // 接收解码帧
        while (ret >= 0 && mIsRunning) {
            ret = avcodec_receive_frame(mVideoCodecCtx, frame);
            if (ret < 0) break;

            // 创建视频帧对象
            VideoFrame videoFrame;
            videoFrame.frame = av_frame_clone(frame);
            
            // 计算精确时间戳
            if (frame->pts != AV_NOPTS_VALUE) {
                videoFrame.pts = frame->pts * av_q2d(mVideoStream->time_base);
            }
            
            mVideoFrameQueue.push(videoFrame);
        }
    }
}
```

#### 音频解码线程

```cpp
void PlayerCore::audioDecodeThread() {
    AVFrame* frame = av_frame_alloc();
    
    while (mIsRunning) {
        AudioPacket audioPkt;
        if (!mAudioPacketQueue.pop(audioPkt)) continue;

        avcodec_send_packet(mAudioCodecCtx, audioPkt.pkt);
        
        while (avcodec_receive_frame(mAudioCodecCtx, frame) >= 0) {
            // 音频重采样处理
            if (mSwrCtx && mResampleBuffer) {
                int out_samples = swr_convert(mSwrCtx, 
                    mResampleBuffer, mMaxResampleSamples,
                    (const uint8_t**)frame->data, frame->nb_samples);
                
                if (out_samples > 0) {
                    // 直接写入音频渲染器
                    size_t pcm_size = out_samples * 2 * sizeof(int16_t);
                    mAudioRenderer->writePCM(mResampleBuffer[0], pcm_size);
                }
            }
        }
    }
}
```

- 使用FFmpeg的`avcodec_send_packet()`和`avcodec_receive_frame()`进行解码
- 音频重采样：将各种格式统一转换为44.1kHz立体声16位PCM
- 时间戳转换：`pts * time_base`得到秒为单位的播放时间

#### 3. OpenGL ES视频渲染 - 同步显示

#### 初始化OpenGL环境

```cpp
int GLRender::initEGL() {
    // 获取EGL显示连接
    mEGLDisplay = eglGetDisplay(EGL_DEFAULT_DISPLAY);
    eglInitialize(mEGLDisplay, &major, &minor);
    
    // 配置EGL支持OpenGL ES 3.0
    EGLint configAttribs[] = {
        EGL_RENDERABLE_TYPE, EGL_OPENGL_ES3_BIT,
        EGL_SURFACE_TYPE, EGL_WINDOW_BIT,
        EGL_RED_SIZE, 8, EGL_GREEN_SIZE, 8, EGL_BLUE_SIZE, 8,
        EGL_NONE
    };
    
    eglChooseConfig(mEGLDisplay, configAttribs, &config, 1, &numConfigs);
    mEGLSurface = eglCreateWindowSurface(mEGLDisplay, config, mWindow, nullptr);
    
    // 创建OpenGL ES 3.0上下文
    EGLint contextAttribs[] = { EGL_CONTEXT_CLIENT_VERSION, 3, EGL_NONE };
    mEGLContext = eglCreateContext(mEGLDisplay, config, EGL_NO_CONTEXT, contextAttribs);
}
```

#### YUV420P到RGB着色器

```cpp
// 片段着色器 - YUV转RGB
static const char* FRAGMENT_SHADER = R"(
    #version 300 es
    precision mediump float;
    in vec2 vTexCoord;
    out vec4 FragColor;

    uniform sampler2D yTexture;
    uniform sampler2D uTexture; 
    uniform sampler2D vTexture;

    void main() {
        float y = texture(yTexture, vTexCoord).r;
        float u = texture(uTexture, vTexCoord).r - 0.5;
        float v = texture(vTexture, vTexCoord).r - 0.5;

        // BT.601 YUV到RGB转换
        float r = y + 1.402 * v;
        float g = y - 0.344136 * u - 0.714136 * v;
        float b = y + 1.772 * u;

        FragColor = vec4(clamp(r,0.0,1.0), clamp(g,0.0,1.0), clamp(b,0.0,1.0), 1.0);
    }
)";
```

#### 渲染YUV帧

```cpp
void GLRender::render(AVFrame* frame) {
    // 绑定EGL上下文
    eglMakeCurrent(mEGLDisplay, mEGLSurface, mEGLSurface, mEGLContext);
    
    // 更新YUV纹理
    glBindTexture(GL_TEXTURE_2D, mTextures[0]);
    glTexSubImage2D(GL_TEXTURE_2D, 0, 0, 0, mVideoWidth, mVideoHeight,
                    GL_LUMINANCE, GL_UNSIGNED_BYTE, frame->data[0]);
    
    glBindTexture(GL_TEXTURE_2D, mTextures[1]);
    glTexSubImage2D(GL_TEXTURE_2D, 0, 0, 0, mVideoWidth/2, mVideoHeight/2,
                    GL_LUMINANCE, GL_UNSIGNED_BYTE, frame->data[1]);
                    
    glBindTexture(GL_TEXTURE_2D, mTextures[2]);
    glTexSubImage2D(GL_TEXTURE_2D, 0, 0, 0, mVideoWidth/2, mVideoHeight/2,
                    GL_LUMINANCE, GL_UNSIGNED_BYTE, frame->data[2]);

    // 绘制全屏四边形
    glUseProgram(mProgram);
    glBindVertexArray(g_VAO);
    glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, 0);
    
    // 交换缓冲区显示
    eglSwapBuffers(mEGLDisplay, mEGLSurface);
}
```

#### 4. AAudio音频播放 - 异步回调

#### 配置AAudio流

```cpp
int AudioRender::configure(int32_t sampleRate, int32_t channelCount, aaudio_format_t format) {
    AAudioStreamBuilder* builder = nullptr;
    AAudio_createStreamBuilder(&builder);
    
    // 配置音频流参数
    AAudioStreamBuilder_setDirection(builder, AAUDIO_DIRECTION_OUTPUT);
    AAudioStreamBuilder_setSharingMode(builder, AAUDIO_SHARING_MODE_SHARED);
    AAudioStreamBuilder_setSampleRate(builder, sampleRate);
    AAudioStreamBuilder_setChannelCount(builder, channelCount);
    AAudioStreamBuilder_setFormat(builder, format);
    
    // 设置低延迟回调模式
    AAudioStreamBuilder_setDataCallback(builder, dataCallback, this);
    AAudioStreamBuilder_setPerformanceMode(builder, AAUDIO_PERFORMANCE_MODE_LOW_LATENCY);
    
    AAudioStreamBuilder_openStream(builder, &mStream);
}
```

#### 异步音频回调

```cpp
aaudio_data_callback_result_t AudioRender::dataCallback(AAudioStream* stream, 
                                                       void* userData,
                                                       void* audioData, 
                                                       int32_t numFrames) {
    AudioRender* render = static_cast<AudioRender*>(userData);
    
    // 计算需要的PCM数据量
    size_t bytesNeeded = numFrames * render->mChannelCount * sizeof(int16_t);
    
    // 从环形缓冲区读取数据
    size_t bytesRead = render->mRingBuffer->read(
        static_cast<uint8_t*>(audioData), bytesNeeded);
    
    // 数据不足时填充静音
    if (bytesRead < bytesNeeded) {
        uint8_t* buffer = static_cast<uint8_t*>(audioData);
        memset(buffer + bytesRead, 0, bytesNeeded - bytesRead);
    }
    
    return AAUDIO_CALLBACK_RESULT_CONTINUE;
}
```

```cpp
// 写入PCM数据到环形缓冲区
size_t AudioRender::writePCM(const uint8_t* data, size_t size) {
    return mRingBuffer->write(data, size);
}
```

#### 5. 播放控制 - 播放与暂停

#### 启动播放

```cpp
void PlayerCore::start() {
    mIsRunning = true;
    mIsPaused = false;
    
    // 启动音频渲染器
    if (mHasAudio && mAudioRenderer) {
        mAudioRenderer->start();
    }
    
    // 启动所有工作线程
    mDemuxThread = std::thread(&PlayerCore::demuxThread, this);
    if (mHasVideo) {
        mVideoDecodeThread = std::thread(&PlayerCore::videoDecodeThread, this);
    }
    if (mHasAudio) {
        mAudioDecodeThread = std::thread(&PlayerCore::audioDecodeThread, this);  
    }
    mRenderThread = std::thread(&PlayerCore::renderThread, this);
}
```

#### 暂停控制

```cpp
void PlayerCore::pause(bool pause) {
    std::unique_lock<std::mutex> lock(mMutex);
    mIsPaused = pause;
    
    // 控制渲染器
    if (mVideoRenderer) {
        mVideoRenderer->pause(pause);
    }
    if (mAudioRenderer) {
        mAudioRenderer->pause(pause);
    }
    
    mCond.notify_all(); // 唤醒所有等待线程
}
```

#### 6. 音视频同步算法

```cpp
void PlayerCore::renderThread() {
    double frameRate = 25.0; // 默认帧率
    if (mHasVideo && mVideoStream->avg_frame_rate.num > 0) {
        frameRate = (double)mVideoStream->avg_frame_rate.num / mVideoStream->avg_frame_rate.den;
    }
    
    while (mIsRunning) {
        VideoFrame videoFrame;
        if (mVideoFrameQueue.try_pop(videoFrame) && videoFrame.frame) {
            
            if (mHasAudio && mAudioRenderer) {
                // 获取音频时钟作为主时钟
                double audioClock = mAudioRenderer->getAudioClock();
                double delay = videoFrame.pts - audioClock;
                
                const double SYNC_THRESHOLD = 0.1;  // 100ms同步阈值
                const double MAX_DELAY = 0.2;       // 200ms最大延迟
                
                if (delay > MAX_DELAY) {
                    // 视频超前太多，等待音频
                    std::this_thread::sleep_for(std::chrono::milliseconds(20));
                    mVideoFrameQueue.push(videoFrame); // 放回队列
                    continue;
                } else if (delay < -MAX_DELAY) {
                    // 视频落后太多，丢弃帧
                    av_frame_free(&videoFrame.frame);
                    continue;
                } else if (delay > SYNC_THRESHOLD) {
                    // 轻微超前，短暂等待
                    int sleepMs = std::min(30, (int)(delay * 1000));
                    std::this_thread::sleep_for(std::chrono::milliseconds(sleepMs));
                }
            }
            
            // 渲染视频帧
            mVideoRenderer->render(videoFrame.frame);
            
            // 更新播放位置
            {
                std::unique_lock<std::mutex> lock(mMutex);
                mCurrentPosition = videoFrame.pts;
                mVideoClock = videoFrame.pts;
            }
            
            av_frame_free(&videoFrame.frame);
        }
    }
}
```

#### 音频时钟实现

```cpp
double AudioRender::getAudioClock() const {
    if (!mIsStarted || !mStream) {
        return mAudioClock.load();
    }
    
    // 获取AAudio流的精确播放位置
    int64_t framesRead = 0;
    int64_t timeNanos = 0;
    aaudio_result_t result = AAudioStream_getTimestamp(mStream, 
                                                     CLOCK_MONOTONIC, 
                                                     &framesRead, 
                                                     &timeNanos);
    
    if (result == AAUDIO_OK && framesRead > 0) {
        double playbackTime = (double)framesRead / mSampleRate;
        double baseClock = mAudioClock.load();
        return baseClock + playbackTime - mBasePlaybackTime;
    }
    
    return mAudioClock.load();
}
```