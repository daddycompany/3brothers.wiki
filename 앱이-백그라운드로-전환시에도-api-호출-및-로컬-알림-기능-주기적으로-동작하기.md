# [레퍼런스]

    func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {

        //백그라운 fetch 시간을 설정 
        application.setMinimumBackgroundFetchInterval(UIApplicationBackgroundFetchIntervalMinimum)
        
        
        application.registerUserNotificationSettings(UIUserNotificationSettings(forTypes: [.Sound, .Alert, .Badge], categories: nil))
        application.beginBackgroundTaskWithName("showNotification", expirationHandler: nil)
        
        return true
    }


***


      func application(application: UIApplication,performFetchWithCompletionHandler completionHandler:(UIBackgroundFetchResult) -> Void){
        print("application performFetchWithCompletionHandler")
        //ios에서 fetch 되었을때 실행하고 싶은 코드를 작성 
        ViewController.mainView.refreshStockItem()

        completionHandler(UIBackgroundFetchResult.NewData)
    }



# [참고 링크]
* https://www.raywenderlich.com/92428/background-modes-ios-swift-tutorial_
* http://avilos.codes/mobile/ios-swift/ios-swift-%EB%A9%80%ED%8B%B0%ED%83%9C%EC%8A%A4%ED%82%B9multitasking-%EB%B0%B1%EA%B7%B8%EB%9D%BC%EC%9A%B4%EB%93%9Cbackground-%ED%8E%98%EC%B9%98fetch/

