<!---
RxSwift is a Swift implementation of [ReactiveX (Reactive Extensions)](https://reactivex.io): a library for composing asynchronous and event-based programs by using observable sequences.

For more information about ReactiveX, see the [Introduction to ReactiveX](http://reactivex.io/intro.html) page.
-->
RxSwift 는 [ReactiveX (Reactive Extensions)](https://reactivex.io)를 Swift 언어로 구현한 것입니다.
ReactiveX 는 observable sequences를 이용하여 비동기, 이벤트 기반의 프로그램을 작성하는 라이브러리입니다.

ReactiveX 에 관한 추가 정보는 [Introduction to ReactiveX](http://reactivex.io/intro.html) 페이지에서 확인하실 수 있습니다.

<!---
### RxSwift is lightweight
RxSwift has no external dependencies and works on all Apple's major platforms such as Mac, iPhone, Apple Watch and Apple Tv.
Its implementation relies on the Grand Central Dispatch library and doesn't include any dependencies to Cocoa, that are, instead, a fundamental part of the extension called RxCocoa.

_Note: The support of Linux is under active development and will be officially added with Swift 3.0._
-->
### RxSwift 는 가볍습니다.(lightweight)
RxSwift 는 외부 의존성이 없으며 Mac, iPhone, Apple Watch, Apple Tv 등 모든 Apple 플랫폼에서 동작합니다.
RxSwift 구현은 Grand Central Dispatch 라이브러리에 의존하고 있으며, Cocoa 와는 어떠한 의존성도 가지고 있지 않습니다. 대신, RxCocoa 를 통해 관련 기능을 지원하고 있습니다.

_Note: 리눅스 운영체제에 대한 지원은 현재 개발중이며, Swift3.0 부터 공식적으로 추가될 예정입니다._

<!---
### RxSwift is polyglot
Rx is well known as a framework and abstraction to work with asynchronous data streams, for this reason this abstraction is available for many different languages: [Rx.NET](https://rx.codeplex.com), [RxJava](https://github.com/ReactiveX/RxJava), [RxJS](https://github.com/ReactiveX/rxjs) and many others.
-->
### RxSwift 는 polyglot 입니다.(역자 주 : polyglot. 다른 프로그래밍 언어에서도 비슷한 코드 형태를 지니고 있는 것)
Rx 는 비동기 데이터 스트림을 처리하기 위한 추상화와 프레임워크로 잘 알려져 있으며, 이러한 이유 때문에 Rx 는 여러 가지 언어로 구현되었습니다 : [Rx.NET](https://rx.codeplex.com), [RxJava](https://github.com/ReactiveX/RxJava), [RxJS](https://github.com/ReactiveX/rxjs), 기타 등등.

<!---
### RxSwift is community driven
This project has a big community that is growing day by day, helping in creating new extensions and helpers on top of RxSwift, but also contributing to the development of the library itself.

If you want to contribute, please read the [dedicated document](https://github.com/ReactiveX/RxSwift/blob/master/CONTRIBUTING.md) and join the [Slack channel](http://slack.rxswift.org) to discuss any potential improvement to the library.

The official organization promoting and helping building new extensions for/around RxSwift is called [RxSwift Community](https://github.com/rxswiftcommunity). This organization is a collection of projects part of the RxSwift ecosystem and promotes the quality of projects based on RxSwift.

If you want a list of projects using RxSwift, please check the [official community website](http://community.rxswift.org) or check the [projects using RxSwift on Cocoapods](https://cocoapods.org/?q=uses%3Arxswift).
-->
### RxSwift 는 커뮤니티가 이끌어가는 프로젝트입니다.
RxSwift 프로젝트는 RxSwift 라이브러리 개발 뿐만 아니라, 새로운 extensions 및 RxSwift 위에서 동작하는 helpers 를 작성하는데 서로 도움을 주며 매일매일 성장하고 있는 큰 커뮤니티입니다.

만약 프로젝트에 참여하고 싶다면, 먼저 [dedicated document](https://github.com/ReactiveX/RxSwift/blob/master/CONTRIBUTING.md) 문서를 읽기 바랍니다. [Slack channel](http://slack.rxswift.org) 를 통해 라이브러리와 관련된 토론에 참여할 수도 있습니다.

RxSwift 와 관련된 새로운 기능 구축 지원 및 프로젝트 활성화는 [RxSwift Community](https://github.com/rxswiftcommunity) 에서 담당하고 있습니다. 이곳은 RxSwift 을 기반으로 하는 주요 프로젝트들이 속해있으며 RxSwift 기반의 프로젝트의 품질을 향상시키는 역할을 합니다.

RxSwift 를 사용하는 프로젝트 목록을 확인하고 싶다면, [공식 커뮤니티 홈페이지](http://community.rxswift.org) 또는 [Cocoapods 에서 RxSwift 를 사용한 프로젝트 목록](https://cocoapods.org/?q=uses%3Arxswift)을 참조하세요.
