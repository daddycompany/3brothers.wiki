# [레퍼런스]

    func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
        // Override point for customization after application launch.
        
        //fetch될 시간 단위 설정 
        application.setMinimumBackgroundFetchInterval(UIApplicationBackgroundFetchIntervalMinimum)
        
        //백그라운드로 진입시 task추가 
        application.beginBackgroundTaskWithName("StockAlarm", expirationHandler: nil)
        
        return true
    }
    
    func application(application: UIApplication,performFetchWithCompletionHandler completionHandler:(UIBackgroundFetchResult) -> Void){
        print("application performFetchWithCompletionHandler")
        
        //fetch 될때 호출할 함수         
        ViewController.mainView.refreshStockItem()

        completionHandler(UIBackgroundFetchResult.NewData)
    }
    
 
***

    class ViewController: UIViewController {    
        static var mainView:ViewController!
        override func viewDidLoad() {
            super.viewDidLoad()
            ViewController.mainView = self
        }
        func refreshStockItem(){
           //데이터 로드 및 UI변경
        }
    }


# [Apple Developer 문서]
https://developer.apple.com/library/content/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/BackgroundExecution/BackgroundExecution.html#//apple_ref/doc/uid/TP40007072-CH4-SW1

# [참고 링크]
* https://www.raywenderlich.com/92428/background-modes-ios-swift-tutorial_
* http://avilos.codes/mobile/ios-swift/ios-swift-%EB%A9%80%ED%8B%B0%ED%83%9C%EC%8A%A4%ED%82%B9multitasking-%EB%B0%B1%EA%B7%B8%EB%9D%BC%EC%9A%B4%EB%93%9Cbackground-%ED%8E%98%EC%B9%98fetch/
* http://qiita.com/SatoTakeshiX/items/8e1489560444a63c21e7

* http://stackoverflow.com/questions/36148589/run-a-swift-2-0-app-forever-in-background-to-update-location-to-server
* http://stackoverflow.com/questions/33173453/update-location-in-background-every-n-minutes-forever-in-swift-2-0

NSURLSessions Background
* https://realm.io/news/gwendolyn-weston-ios-background-networking/

음원 재생을 통한 백그라운드 테스크 유지 라이브러리 
* https://github.com/yarodevuci/backgroundTask
* http://blog.dkaminsky.info/2013/01/27/keep-your-ios-app-running-in-background-forever/
