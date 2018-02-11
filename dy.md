# IJK编译报错动态库配置


## 1.原因
KSYMediaPlayer_iOS库与其他音视频库底层冲突，用动态库解决。
## 2.解决方法

### 2.1 去掉静态库依赖
第一步： 首先去掉LQADemo文件夹下面Podfile的KSYMediaPlayer_iOS的依赖。
去掉 Podfile文件  pod 'KSYMediaPlayer_iOS','~>3.0.1'。

第二步： 其次去掉LQADemo文件夹下面LQASDK.podspec的KSYMediaPlayer_iOS的依赖。
去掉LQASDK.podspec  s.dependency "KSYMediaPlayer_iOS"。

### 2.2 下载KSYMediaPlayer_iOS动态库
第一步：下载KSYMediaPlayer_iOS动态库
请您移步[https://github.com/ksvc/KSYLive_iOS](https://github.com/ksvc/KSYLive_iOS)  

下载工程后，进入releaseFramework文件夹，执行脚本

```
./release-libKSYLive.sh KSYMediaPlayer lite[或vod] dy
```

运行完成后，即可在../framework/dynamic文件夹中看到KSYMediaPlayer.framework，其中包含了arm64、armv7、armi386、armx86_64四个平台。

第二步： 移动KSYMediaPlayer.framework
把KSYMediaPlayer.framework移动到LQADemo文件夹下面的libs文件夹下面。

执行pod install

### 2.3 配置脚本 
 
按照下面步骤

![](https://raw.githubusercontent.com/wiki/ksvc/LQA_iOS/images/script.jpg)

脚本代码

```
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

# This script loops through the frameworks embedded in the application and
# removes unused architectures.
find "$APP_PATH" -name 'KSYMediaPlayer.framework' -type d | while read -r FRAMEWORK
do
FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"
echo "Executable is $FRAMEWORK_EXECUTABLE_PATH"

EXTRACTED_ARCHS=()

for ARCH in $ARCHS
do
echo "Extracting $ARCH from $FRAMEWORK_EXECUTABLE_NAME"
lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
done

echo "Merging extracted architectures: ${ARCHS}"
lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
rm "${EXTRACTED_ARCHS[@]}"

echo "Replacing original executable with thinned version"
rm "$FRAMEWORK_EXECUTABLE_PATH"
mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done

```

### 2.4 总结

**调试支持平台：arm64、armv7、armi386、armx86_64。发布appStore的支持平台为 armv7, arm64**



     

