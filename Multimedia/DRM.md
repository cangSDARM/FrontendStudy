- DRM(Digital Rights Management): 指以一定的计算方法，实现对数字内容的保护
- CDM(Content Decryption Module): 指客户端软件/硬件提供的沙箱模块，用于 DRM 加解密

## Web DRM (Encrypted Media Extensions)

视频流应是 DASH 或 HLS，否则 Web DRM 不会正常工作

基于 [keySystem](https://tools.axinom.com/capabilities/drminfo) 选择 CDM

|                  keySystem                  |                         说明                          |
| :-----------------------------------------: | :---------------------------------------------------: |
|               org.w3.clearkey               |               仅测试用 (JWT 格式加解密)               |
|                com.apple.fps                |         Apple FairPlay (Safari 只有 FairPlay)         |
|             com.widevine.alpha              |                    Chrome Widevine                    |
| com.microsoft.playready.recommendation.3000 | Windows PlayReady (Xbox/WindowsNative 只有 PlayReady) |
|   com.microsoft.playready.recommendation    |                     SL2000 的环境                     |

简单流程:

```js
const video = document.querySelector("video");
let ensurePromise;
function EnsureMediaKeysBind(keySystem, options) {
  if (ensurePromise) return ensurePromise;

  ensurePromise = navigator
    .requestMediaKeySystemAccess(keySystem, options)
    .then((keySystemAccess) => keySystemAccess.createMediaKeys())
    .then((mediaKeys) => video.setMediaKeys(mediaKeys));
  return ensurePromise;
}
async function UpdateSession(event) {
  // 返回符合 DRM keySystem 标准的 license 
  // 一般为第三方服务按次收费，所以得走自己后端限流+鉴权+缓存
  const license = await fetch("/license", {
    method: "POST",
    body: event.message, // CDM 给的 challenge
    headers: {
      "Content-Type": "application/octet-stream",
    },
  }).then((r) => r.arrayBuffer());
  event.target.update(license);
}

video.addEventListener("encrypted", (event) => {
  // 请求并绑定 CDM
  EnsureMediaKeysBind(keySystem, [
    {
      initDataTypes: ["cenc"],
      videoCapabilities: [
        {
          contentType: 'video/mp4; codecs="avc1.42E01E"',
          robustness: "HW_SECURE_ALL",
        },
      ],
    },
  ]).then(async () => {
    const session = video.mediaKeys.createSession();
    // 等待 CDM 生成 challenge
    session.addEventListener("message", UpdateSession);
    // challenge 后密钥交换
    session.addEventListener("keystatuseschange", (ev) => {
      ev.target.keyStatuses.forEach((entry) => {
        console.log(
          "session %s, key=%s, status=%s",
          ev.target.sessionId,
          entry[0],
          entry[1],
        );
      });
    });
    // event 携带了解密需要的内容
    await session.generateRequest(event.initDataType, event.initData);
  });
});
```
