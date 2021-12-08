# 시작하기 전에(Git Wiki)
버즈애드 SDK와 앱을 연동하기 전에 SDK의 기능, 이 가이드를 활용하는 방법, SDK 설치 요구 사양, 버즈애드가 제공하는 광고 지면의 유형에 대해 알아 보세요.
## 이 가이드에 대해
이 가이드는 버즈애드 Android용 SDK(이하 SDK 또는 버즈애드 SDK)를 사용해 앱에 광고 지면을 연동하는 방법과 기능을 안내합니다. 각 OS용 SDK의 버전별로 제공되는 가이드를 선택한 후 지면 생성과 구현 등 연동 순서에 따라 차례대로 열람하거나, 마이그레이션, API 참고, 기타 부가 기능 설정 등 원하는 주제에 맞는 토픽을 선택할 수도 있습니다.
버즈애드를 앱에 처음 연동하는 경우, 해당하는 OS와 원하는 SDK 버전을 선택해 가이드의 안내에 따라 순서대로 연동을 진행해 보세요. 이미 버즈애드를 앱에 연동한 상태에서 최신 버전으로 마이그레이션하거나 지면을 확장하거나 등 추가 작업이 필요한 경우, 필요한 정보가 포함된 토픽을 참고해 원하는 작업을 수행해 보세요.
참고: 이 가이드에서는 연동 방법을 설명할 때 작업의 주체를 명확하게 구분하기 위해 앱에 SDK를 연동하는 여러분을 ‘매체사’라고 지칭하기도 합니다.
## 버즈애드 SDK란?
버즈빌의 AI 기술 기반의 정교한 사용자 타겟팅, 더 많은 사용자 유입을 유도하는 독창적인 지면 연동과 유입 경로 설계, 국내 최대 물량의 광고를 공급하는 버즈빌의 버즈애드 SDK는 앱의 역량을 강화하고 수익을 극대화합니다. 기본 연동까지 1시간이면 충분한 쉽고 빠른 SDK 탑재를 통해 한 단계 진화된 앱의 수익 창출을 시작하세요.
### 지원 기능
* 자체 또는 외부의 포인트 적립 서버와 연동되는 리워드 광고
* 인앱 지면인 피드, 네이티브, 인터스티셜 연동
* 앱 외부에서 피드로 진입할 수 있는 팝 지면, 푸시 알림 연동
### SDK 업데이트 정보
SDK 사이즈는 연동하려는 지면의 유형에 따라 상이하며, 공유 라이브러리 사용 여부에 따라 변동이 있을 수 있습니다. 또한 SDK를 연동면서 달라지는 최종 app 및 apk 산출물의 용량은 Dependencies, Proguard/R8 Options, Apk/Bundle 빌드 등에 따라 달라질 수 있습니다. 자세한 내용은 아래 표를 참고하세요.
|1열|2열|3열|
| :---: | :---: | :---: |
|지면 유형|공유 라이브러리|SDK 사이즈|

### 요구 사양
* Android 4.1(API 16) 이상
* Android Studio 3.2 이상
* Gradle 4.0.1 이상
* `compileSdkVersion` 29 이상
* AndroidX
* JDK 1.8
![](https://www.figma.com/file/m4NgNT8fZZa11cLOWNhk1x/Untitled?node-id=0%3A1)

1. 네이티브 지면을 추가하세요.
![피드 개요 화면](https://github.com/HelloWorldFromOlivia/authoting-test/issues/1#issue-1073958537)
* 네이티브 지면을 추가하는 자세한 방법은 [네이티브 기본 설정](https://www.notion.so/Notion-O-a47930fe0ad8460b8c763ea287e9b552#d56ab042e1f646fb85d3de69df9dc33c) 토픽을 참고하세요.
2. 원하는 기능을 구현하세요.
```
final BuzzAdInterstitial buzzAdInterstitial = 
    new BuzzAdInterstitial.Builder("YOUR_INTERSTITIAL_UNIT_ID")
        .buildDialog();
buzzAdInterstitial.load(new InterstitialAdListener() {
    @Override
    public void onAdLoaded() {
        buzzAdInterstitial.show(context);
    }

    @Override
    public void onAdLoadFailed(@Nullable AdError adError) {
        // 광고 호출 실패
    }

    @Override
    public void onAdClosed() {
        super.onAdClosed();
        // Interstitial 지면이 종료됨
    }
});
```
3. `CustomCtaView` 객체에 위에서 설정한 CTA View를 가져오고, `NativeAdViewBinder`에서 광고 데이터를 바인딩하세요.
* 이 글머리 기호 텍스트는 서식 확인을 위해 추가한 글입니다.
* 이 줄도 위와 마찬가지로, 서식 확인을 위해 추가했습니다. 
  * 서식 확인을 위해 추가한 줄입니다.
     * 서식 확인을 위해 추가한 줄입니다.

```
final NativeAdView nativeAdView = findViewById(R.id.your_native_ad_view);

// TODO: CustomCtaView 으로 위의 CTA View를 가져옵니다.  
final CustomCtaView customCtaView = nativeAdView.findViewById(R.id.customCtaView)
                                                .ctaView(customCtaView) ; // TODO: customCtaView으로 설정합니다.
                                                
// TODO: 광고 데이터를 바인딩합니다.
final NativeAdViewBinder viewBinder = new NativeAdViewBinder.Builder(nativeAdView, mediaView)
    .ctaView(customCtaView) // customCtaView로 설정합니다.
    .build();
```
