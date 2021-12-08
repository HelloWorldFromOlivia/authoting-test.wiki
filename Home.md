# 시작하기 전에(Git Wiki)
버즈애드 SDK와 앱을 연동하기 전에 SDK의 기능, 이 가이드를 활용하는 방법, SDK 설치 요구 사양, 버즈애드가 제공하는 광고 지면의 유형에 대해 알아 보세요.
## 이 가이드에 대해
이 가이드는 버즈애드 Android용 SDK(이하 SDK 또는 버즈애드 SDK)를 사용해 앱에 광고 지면을 연동하는 방법과 기능을 안내합니다. 각 OS용 SDK의 버전별로 제공되는 가이드를 선택한 후 지면 생성과 구현 등 연동 순서에 따라 차례대로 열람하거나, 마이그레이션, API 참고, 기타 부가 기능 설정 등 원하는 주제에 맞는 토픽을 선택할 수도 있습니다.\
버즈애드를 앱에 처음 연동하는 경우, 해당하는 OS와 원하는 SDK 버전을 선택해 가이드의 안내에 따라 순서대로 연동을 진행해 보세요. 이미 버즈애드를 앱에 연동한 상태에서 최신 버전으로 마이그레이션하거나 지면을 확장하거나 등 추가 작업이 필요한 경우, 필요한 정보가 포함된 토픽을 참고해 원하는 작업을 수행해 보세요.\
참고: 이 가이드에서는 연동 방법을 설명할 때 작업의 주체를 명확하게 구분하기 위해 앱에 SDK를 연동하는 여러분을 ‘매체사’라고 지칭하기도 합니다.
## 버즈애드 SDK란?
버즈빌의 AI 기술 기반의 정교한 사용자 타겟팅, 더 많은 사용자 유입을 유도하는 독창적인 지면 연동과 유입 경로 설계, 국내 최대 물량의 광고를 공급하는 버즈빌의 버즈애드 SDK는 앱의 역량을 강화하고 수익을 극대화합니다. 기본 연동까지 1시간이면 충분한 쉽고 빠른 SDK 탑재를 통해 한 단계 진화된 앱의 수익 창출을 시작하세요.
### 지원 기능
* 자체 또는 외부의 포인트 적립 서버와 연동되는 리워드 광고
* 인앱 지면인 피드, 네이티브, 인터스티셜 연동
* 앱 외부에서 피드로 진입할 수 있는 팝 지면, 푸시 알림 연동
* 피드로 진입할 수 있는 앱 UI 엔트리 포인트 생성
* SDK 제공 기본 UI를 통한 지면 구현 및 다양한 기능 설정
* 뷰 커스터마이징을 통한 지면 구현
* 코드 수정이 필요 없는 지면 기능 설정
* 동영상 광고 재생 옵션 설정
* 추가 ADN 연동
### SDK 업데이트 정보
버즈애드 안드로이드용 SDK v3.00.0의 릴리즈 뉴스와 체인지 로그, 샘플 코드를 버즈빌케어에서 확인하세요.
### SDK 사이즈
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
## BuzzAd 지면 유형
앱과 연동할 수 있는 버즈빌 리워드 광고의 다양한 인앱 및 앱 외부 지면에 대해 알아보세요.
### 피드(Feed)
매체사 브랜드에 자연스럽게 어울리는 디자인으로 구현되어 사용자 경험을 저해하지 않으면서도 오퍼월처럼 한꺼번에 다양한 광고를 보여줄 수 있는 버즈빌의 독창적인 지면입니다. 피드에는 사용자가 원하는 유형의 광고만 모아서 보여주는 커스텀 탭과 필터 기능도 탑재되어 있으며, 네이티브나 인터스티셜, 팝, 푸시 알림에서 피드로 진입해 더 많은 광고 노출을 위한 경로 설계가 가능합니다.
![](https://github.com/HelloWorldFromOlivia/authoting-test/issues/1#issue-1073958537)
### 네이티브(Native)
Native는 앱 화면과 자연스럽게 임베드되는 앱 맞춤형 광고입니다. 타이틀, 아이콘 등 UI가 개별적으로 제공되므로 자유롭게 구성할 수 있습니다.
1. 네이티브 지면을 추가하세요.
 * 네이티브 지면을 추가하는 자세한 방법은 [네이티브 기본 설정](https://www.notion.so/Notion-O-a47930fe0ad8460b8c763ea287e9b552#d56ab042e1f646fb85d3de69df9dc33c) 토픽을 참고하세요.
 * 지면을 추가할 때 오류가 발생하면 버즈빌 담당자에게 연락하세요.
2. 원하는 기능을 구현하세요.
```ruby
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
###푸시 알림(Push)
1. 뷰 레이아웃(`view_customized_cta.xml`)을 구현하세요.\
다음은 레이아웃 리소스로 뷰 레이아웃을 구현한 예시입니다.
```ruby
<!-- view_customized_cta.xml -->

<LinearLayout
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="@color/colorPrimaryDark"
    ...(생략)...>
    <TextView
        android:id="@+id/textCta"
        ...(생략)...
        tools:text="CTA 텍스트"/>

    <ImageView
        android:id="@+id/imageReward"
        android:layout_width="24dp"
        android:layout_height="24dp"
        android:src=[아이콘 이미지 리소스] />

    <TextView
        android:id="@+id/textReward"
        ...(생략)...
        tools:text="+1"/>
</LinearLayout>
```
2. `CtaView`를 상속하는 서브클래스를 생성하세요. 다음은 CTA View 클래스를 생성한 예시입니다.
```ruby
public class CustomCtaView extends CtaView {
    private final ImageView rewardImageView;
    private final TextView rewardTextView;
    private final TextView ctaTextView;

    public CustomCtaView(@NonNull Context context) {
        this(context, null);
    }

    public CustomCtaView(@NonNull Context context, @Nullable AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public CustomCtaView(@NonNull Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);

        inflate(getContext(), R.layout.bz_view_customized_cta, this);
        this.rewardImageView = findViewById(R.id.imageReward);
        this.rewardTextView = findViewById(R.id.textReward);
        this.ctaTextView = findViewById(R.id.textCta);
    }

    @NonNull
    @Override
    public TextView rewardTextView() {
        return rewardTextView;
    }

    @NonNull
    @Override
    public TextView ctaTextView() {
        return ctaTextView;
    }

    @NonNull
    @Override
    public ImageView rewardImageView() {
        return rewardImageView;
    }
}
``` 
3. Native 광고 레이아웃에서 자체 구현한 CTA 뷰를 사용하세요. 다음은 레이아웃 예시입니다.
```ruby
<com.buzzvil.buzzad.benefit.presentation.nativead.NativeAdView
    android:id="@+id/native_ad_view">
    <com.buzzvil.buzzad.benefit.presentation.media.MediaView
        android:id="@+id/mediaView"/>
    <TextView
        android:id="@+id/textTitle"/>
    <TextView
        android:id="@+id/textDescription"/>    
    <ImageView
        android:id="@+id/imageIcon"/>        
    <!-- CtaView 서브클래스로 Cta View를 등록합니다. -->
    <com.your.packagename.CustomCtaView
        android:id="@+id/customCtaView"/>
</com.buzzvil.buzzad.benefit.presentation.nativead.NativeAdView>
``` 
4. `CustomCtaView` 객체에 위에서 설정한 CTA View를 가져오고, `NativeAdViewBinder`에서 광고 데이터를 바인딩하세요.
 * 이 글머리 기호 텍스트는 서식 확인을 위해 추가한 글입니다.
 * 이 줄도 위와 마찬가지로, 서식 확인을 위해 추가했습니다. 
  * 서식 확인을 위해 추가한 줄입니다.
   * 서식 확인을 위해 추가한 줄입니다.
```ruby
final NativeAdView nativeAdView = findViewById(R.id.your_native_ad_view);

// TODO: CustomCtaView 으로 위의 CTA View를 가져옵니다.  
final CustomCtaView customCtaView = nativeAdView.findViewById(R.id.customCtaView)
                                                .ctaView(customCtaView) ; // TODO: customCtaView으로 설정합니다.
                                                
// TODO: 광고 데이터를 바인딩합니다.
final NativeAdViewBinder viewBinder = new NativeAdViewBinder.Builder(nativeAdView, mediaView)
    .ctaView(customCtaView) // customCtaView로 설정합니다.
    .build();
```
SDK에서 제공하는 `DefaultCtaView`로 구현한 CTA 버튼의 디자인을 변경하려면 [CTA 버튼 커스터마이팅하기](https://buzzvil.atlassian.net/wiki/spaces/BDG/pages/2503248117/ver+3.0.x+8.#CTA-%EB%B2%84%ED%8A%BC-%EC%BB%A4%EC%8A%A4%ED%84%B0%EB%A7%88%EC%9D%B4%EC%A7%95%ED%95%98%EA%B8%B0) 토픽을 참고하세요.\
오류가 발생할 수 있는 상황을 알리는 정보 패널입니다. 서식과 아이콘이 이대로 Import되면 좋겠습니다.