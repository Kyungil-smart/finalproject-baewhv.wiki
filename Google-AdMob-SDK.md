## 광고를 위한 사전 준비 

1. 가장 먼저 [google admob](https://admob.google.com/intl/ko/home/?_gl=1*1hrsz91*_up*MQ..*_ga*MTUyNjgzNjU2LjE3ODIzNzI5OTM.*_ga_6R1K8XRD9P*czE3ODIzNzI5OTIkbzEkZzEkdDE3ODIzNzM4OTkkajU5JGwwJGgw) 페이지에 가입 
2. 홈 탭에서 앱 추가를 통해 앱ID를 확보해야합니다 (테스트용 id 발급은 따로 없는 것으로 보임) 앱ID의 영우 앱 생성 이후 설정 탭에 들어가면 찾을 수 있다 
3. 이후 광고 단위 형식을 선택 (선택을 통한 광고 시청을 하는 리워드 타입이 제일 잘 맞을 것으로 예상됨)을 통해 광고 단위 ID도 발급을 받게 되면 사전 준비는 끝난다
    -  3-1. 일단 테스트를 위해 테스트 광고 id를 사용할 예정이다 (테스트 계정에서 광고단위ID 이용시 제제를 당할 수 있다고 함) [테스트 광고 ID](https://developers.google.com/admob/android/test-ads?hl=ko)
4. 이후 유니티에서 사용하기 위한 sdk [구글 ads SDK](https://github.com/googleads/googleads-mobile-unity/releases/tag/v11.2.0)를 받아줍니다 
5. 다운 받은 유니티 패키지 적용 이후 
<img width="587" height="777" alt="image" src="https://github.com/user-attachments/assets/d9fdc4b5-72ef-4e30-873d-e557fd4f3d73" />
 
세팅 페이지로 들어가서
 
<img width="352" height="103" alt="image" src="https://github.com/user-attachments/assets/0b4dff78-0688-4f58-84fd-5771110bf304" />

앱 id 부분에 발급받은 id들을 입력 까지가 구글 ads 사용을 위한 준비 작업

- 이후 사용을 위한 sdk 초기화 작업 
```csharp
public class AdsController : BaseManager<AdsController>
{
    // 발급 받은 or 테스트 광고 단위 ID
    private string adId = "ca-app-pub-3940256099942544/5224354917";

    // 광고 단위 유형에 따른 다른 불러오기 

    // 보상형 광고
    private RewardedAd _rewardedAd;

    // 배너형 광고
    private BannerView _bannerView;

    // 전면 광고 (선택이 아닌 특정 시점에 강제 실행)
    private InterstitialAd _interstitialAd;

    // 보상형 전면 광고 (강제 실행이지만 보상이 있음)
    private RewardedInterstitialAd _rewardedInterstitialAd;
    
    // 게임 로딩 광고 
    private AppOpenAd _appOpenAd;
    
    private void Start()
    {
        // 광고 설정 
        RequestConfiguration requestConfiguration = new RequestConfiguration
        {
            // 아동용 광고 설정                             어린 아동용 광고가 필요할 경우           그냥 광고면 될 경우 
            TagForChildDirectedTreatment = isKidApp ? TagForChildDirectedTreatment.True : TagForChildDirectedTreatment.False,
            
            // 동의 연령 미달 광고 설정                         청소년 미성년자인가                   아닌가 
            TagForUnderAgeOfConsent = isKidApp ? TagForUnderAgeOfConsent.True : TagForUnderAgeOfConsent.False,
            
            // 콘텐츠 등급 지정  G : 전체 이용가 , PG : 12세 이상 이용 , MA : 청불등급(성인광고) , T : 설명상 15세 이상 느낌 보이긴 함 (Content suitable for teen and older audiences.)
            MaxAdContentRating = MaxAdContentRating.G , PG , MA , T
        };
        
        // 방금 설정한 리퀘스트 설정을 광고에 적용
        MobileAds.SetRequestConfiguration(requestConfiguration);

        // 광고를 사용하기 위한 준비 작업 (구글 서버와의 통신을 위한 시간이 조금 소요됨으로) 콜백함수로 관리 
        MobileAds.Initialize((InitializationStatus status) =>
        {
            if (status == null)
            {
                Debug.LogError("SDK 초기화 실패");
                return;
            }
            Debug.Log("SDK 초기화 완료");

            // 구글 ads 같은 경우 외부 백그라운드 스레드이기 떄문에 메인 스레드에 있는 유니티 로직에 함부로 손대면 게임이 멈춰버림 
            // 이를 멈추지 않도록 유니티 메인 스레드와 sdk 이벤트를 동기화 시켜주는 역할 
            MobileAdsEventExecutor.ExecuteInUpdate(LoadAds);
        });
    }

    private void OnDestroy()
    {
        if (_rewardedAd != null) _rewardedAd.Destroy();
    }

    // 광고를 받기위한 매서드
    public void LoadAds()
    {
        // 기존에 다 본 광고 제거 (메모리 누수 방지)
        if (_rewardedAd != null)
        {
            _rewardedAd.Destroy();
            _rewardedAd = null;
        }

        // 구글 서버에 보낼 광고 리퀘스트 (서버에 광고 달라고 요청)
        AdRequest request = new();

        // 크기 지정이 필요한 배너 광고의 경우  사이즈와       위치 설정 가능  (이외에 전면광고의 경우 스마트폰 크기에 맞춰서 전체 화면으로 나온다고 함)
        _bannerView = new BannerView(adId, AdSize.Banner, AdPosition.Bottom);
        // 배너 광고는 리퀘스트에 담아주면 로드 완료 
        _bannerView.LoadAd(request);

        // 실제 광고 로드 :아이디  리퀘스트   받아올 광고       광고 못받은 이유 
        RewardedAd.Load(adId, request, (RewardedAd ad, LoadAdError error) =>
        {
            if (error != null || ad == null)
            {
                Debug.LogError($"광고 로드 실패 : {error}");
                return;
            }

            // 광고로 인한 매출을 확인 하고 싶을 때 
            _rewardedAd.OnAdPaid += (AdValue value) =>
            {
                Debug.Log($"수익 : {value.Value}");
            };
            
            // 유저의 광고 클릭 횟수를 확인 하고 싶을 때
            int clicknum = 0;
            _rewardedAd.OnAdClicked += () =>
            {
                clicknum++;
                Debug.Log("유저가 광고를 클릭하고 넘어감 : 유저 -1");
            };
            
            // 광고가 노출됨을 카운트 하고 싶을 때 
            _rewardedAd.OnAdImpressionRecorded += () =>
            {
                Debug.Log("광고가 노출됨");
            };
            
            // 광고가 열렸을때 게임의 사운드와 같은 게임 로직을 멈추기 위해 
            _rewardedAd.OnAdFullScreenContentOpened += () =>
            {
                // Service.Get<SoundManager>?.MuteSound();
            };

            // 유저가 광고를 다 안보고 광고 창을 닫을 경우 
            _rewardedAd.OnAdFullScreenContentClosed += () =>
            {
                MobileAdsEventExecutor.ExecuteInUpdate(LoadAds);
            };
            
            // 광고 표시 도중 (인터넷 끊김) 과 같은 에러로 인해 광고가 끊겼을 경우
            _rewardedAd.OnAdFullScreenContentFailed += (AdError adError) =>
            {
                MobileAdsEventExecutor.ExecuteInUpdate(LoadAds);
            };

            _rewardedAd = ad;
            Debug.Log("광고 로드 성공");
        });
    }

    // 받아온 광고를 화면에 띄우기 위한 매서드
    public void ShowRewardedAd(Action rewardedAdOpen)
    {
        // 받아온 광고가 있고           화면에 띄울 수 있는 상태라면
        if (_rewardedAd != null && _rewardedAd.CanShowAd())
        {
            // 광고 틀어!
            _rewardedAd.Show((Reward reward) =>
            {
                MobileAdsEventExecutor.ExecuteInUpdate(() =>
                {
                    // 광고에 대한 보상을 적용
                    rewardedAdOpen?.Invoke();
                    // 다음 광고를 위해 새로운 광고 로드
                    LoadAds();
                });
            });
        }
        else
        {
            Debug.Log("광고 없다");
            // 광고 없으니 로드 !
            LoadAds();
        }
    }
}
```