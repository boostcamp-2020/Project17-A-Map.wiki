### 네이버 Map SDK 사용 시 “OBJC_CLASS$_OOO” 타입의 오류 발생
- 문제상황
  - 한 팀원이 프로젝트를 git clone 으로 처음 내려받고나서 pod install 후 프로젝트 빌드 시 “OBJC_CLASS$_OOO” 타입의 오류가 발생했음.
  - 멘토님이 제공해주신 Map SDK 설치 가이드에 안내되어 있는 같은 상황에서의 오류 해결 방법이 통하지 않았음.
    - <img width="700" alt="image" src="https://user-images.githubusercontent.com/44656036/99369626-0117ae00-2900-11eb-8ed7-d9911c8353b8.png">

- 추측원인
  - ?
- 해결
  - 코코아팟의 캐시를 날리고 NMapsMap을 지웠다가 다시 install 하는 방법만 시도했는데 **Pods 폴더 자체를 지운 후 시도해보니 되었음.**
    > 참고    
    > [iOS 에서 네이버 지도 띄우는 방법](https://medium.com/@kiljh11/ios-에서-네이버-지도-띄우는-방법-ad589928a66b)
