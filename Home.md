# Logging

* 스크린 tracking : screen_view

https://firebase.google.com/docs/analytics/screenviews

    NSString *screenName = self.title;
    NSString *screenClass = [self.classForCoder description];
    [FIRAnalytics setScreenName:screenName screenClass:screenClass];


*  로그인


    [FIRAnalytics logEventWithName:@“SNS_signin”
         parameters:@{
                    @"google(facebook|twitter)”
    }];


    