**Before planning to make a contribution, please consult with us first. Time is most valuable thing, and we want everybody's time to be respected and well spent.**

This page contains approximate roadmap for this project. 

It's purpose is to provide insight into planned future of the project, and to help focus contributions to this project.

In general, it's goal is to provide best reactive framework for Swift language. OSX/iOS support will be added first and Linux support hopefully in the future.

It will try to use as much knowledge, unit tests, architecture and valuable lessions learned from [original RX framework started by Microsoft Research](https://github.com/Reactive-Extensions/Rx.NET/) and combine it with fresh Swift perspective. 

Naming conventions and operators used in RxSwift will try to conform to [reactivex.io](http://reactivex.io/documentation/operators.html). The reasons why that is the case:
* operators are based on math
* they have been tested on multiple platforms and environments (servers, clients, dungeons, comedy shows ...)
* to enable easy communication in cross platform teams

## Pull requests

* Please make pull requests to develop branch.
* If adding new code, please add unit tests in RxTest project and make sure all unit tests are running (`./pre-release-tests.sh`)


# RxSwift

This is the core of the framework. Introducing changes here require special care and ***for now*** adding new features will be done internally by the team. For time efficiency and stability reasons I need to make sure that whoever plans to add code has full picture of how RxSwift (and original Microsoft Research version) is designed.

However, there are some areas where we need help with RxSwift.

- [ ] Adding ObjC wrappers - have no idea how to do this elegantly, but why not :). Ideas, proof of concept, anything :). The internal architecture is prepared for this, just not sure how to do it elegantly in ObjC :)
- [ ] Porting to Swift 2.0
- [ ] Documentation
- [ ] Adding Linux support - looking for somebody with experience with multithreading in Linux 
- [ ] PR for any bug detected

This is internal roadmap

- [ ] repeat operator
- [ ] buffer operator
- [ ] few other operators left on [rx.io](http://reactivex.io/documentation/operators.html) so we have all of them ported

# RxCocoa

***Please focus your contributions here for now***

- [ ] wrappers for all Cocoa/UIKit apis (`rx_delegate` + `rx_reactiveProperties`) - example in `UISearchBar+Rx.swift`
- [ ] unit tests for UI integration
- [ ] find a way to detect is UICollectionView is in the process of animating changes, and if is, then do reload, otherwise animated update (this creates problems for generic animated updates)
- [ ] that's mostly it :)

Internally 

- [ ] adding small optimizations to project

# RxBlocking - new project

***Please focus your contributions here for now***

Blocking operators for RX used mostly for ***unit testing***. 

We need to port [these operators](https://github.com/Reactive-Extensions/Rx.NET/blob/master/Rx.NET/Source/System.Reactive.Linq/Reactive/Linq/Observable.Blocking.cs)