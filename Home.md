# Logging

* 스크린 tracking : screen_view
`fdsfdsfsd`
```https://firebase.google.com/docs/analytics/screenviews
  NSString *screenName = self.title;
  NSString *screenClass = [self.classForCoder description];

  // [START set_current_screen]
  [FIRAnalytics setScreenName:screenName screenClass:screenClass];
  // [END set_current_screen]
[FIRAnalytics setScreenName:screenName screenClass:screenClass];
`

* 로그인
`[FIRAnalytics logEventWithName:@“SNS_signin”
                    parameters:@{
                                   @"google(facebook|twitter)”
}];

case AuthEmail:
      {
        action = [UIAlertAction actionWithTitle:@"Email"
                                          style:UIAlertActionStyleDefault
                                        handler:^(UIAlertAction * _Nonnull action) {
          [self performSegueWithIdentifier:@"email" sender:nil];
        }];
      }
        break;
      case AuthCustom:
      {
        action = [UIAlertAction actionWithTitle:@"Custom"
                                          style:UIAlertActionStyleDefault
                                        handler:^(UIAlertAction * _Nonnull action) {
          [self performSegueWithIdentifier:@"customToken" sender:nil];
        }];
      }
        break;
      case AuthTwitter:
      {
        action = [UIAlertAction actionWithTitle:@"Twitter"
                                          style:UIAlertActionStyleDefault
                                        handler:^(UIAlertAction * _Nonnull action) {
          [[Twitter sharedInstance] logInWithCompletion:^(TWTRSession *session, NSError *error) {
            if (session) {
              // [START headless_twitter_auth]
              FIRAuthCredential *credential =
                  [FIRTwitterAuthProvider credentialWithToken:session.authToken
                                                       secret:session.authTokenSecret];
              // [END headless_twitter_auth]
              [self firebaseLoginWithCredential:credential];
            } else {
              [self showMessagePrompt:error.localizedDescription];
            }
          }];
        }];
      }
        break;
      case AuthFacebook: {
        action = [UIAlertAction actionWithTitle:@"Facebook"
                                          style:UIAlertActionStyleDefault
                                        handler:^(UIAlertAction * _Nonnull action) {
          FBSDKLoginManager *loginManager = [[FBSDKLoginManager alloc] init];
          [loginManager logInWithReadPermissions:@[ @"public_profile", @"email" ]
                              fromViewController:self
                                         handler:^(FBSDKLoginManagerLoginResult *result, NSError *error) {
            if (error) {
              [self showMessagePrompt:error.localizedDescription];
            } else if (result.isCancelled) {
              NSLog(@"FBLogin cancelled");
            } else {
              // [START headless_facebook_auth]
              FIRAuthCredential *credential = [FIRFacebookAuthProvider
                  credentialWithAccessToken:[FBSDKAccessToken currentAccessToken].tokenString];
               // [END headless_facebook_auth]
               [self firebaseLoginWithCredential:credential];
             }
           }];
        }];
      }
        break;
      case AuthGoogle: {
        action = [UIAlertAction actionWithTitle:@"Google"
                                          style:UIAlertActionStyleDefault
                                        handler:^(UIAlertAction * _Nonnull action) {
          // [START setup_gid_uidelegate]
          [GIDSignIn sharedInstance].uiDelegate = self;
          [[GIDSignIn sharedInstance] signIn];
          // [END setup_gid_uidelegate]
        }];
      }
`