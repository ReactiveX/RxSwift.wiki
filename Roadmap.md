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
* If adding new code, please add unit tests in RxTest project and make sure CI isn't broken

[Project] - [Plan]

`*` means all projects

# Short-term plans

## Porting to Swift 2.0 - Kind of done, but still some open issues there

- [ ] RxCocoa - Making `RxDataSourceStarterKit` compilable with Swift 2.0 compiler
- [ ] RxCocoa - find a way to detect is UICollectionView is in the process of animating changes, and if is, then do reload, otherwise animated update (this creates problems for generic animated updates)

## RxSwift 2.0 version

- [ ] * - Transition from `RxResult` to `do`/`throw`/`catch`
- [ ] * - Removing using `RxBox` from `Event` enum.
- [ ] * - Remove using `send*` internally and using `.on(.Next(element))`
- [ ] * - Moving from `>-` to `.` (curried functions to protocol extensions, this is attempt #2) - one of the reasons why `>-` was chosen was to make it future proof, so in case we transition from `>-` to `.`, users could just find replace `>- ` with `.` because of uniqueness of `>-` operator
- [ ] RxSwift - removing `OrDie` prefix for functions that fail and just use compiler `throws` overloads (`mapOrDie` becomes `map`)
- [ ] RxSwift - adding lockless versions of operators to power `RxUnits` project

## Other

- [ ] RxSwift - Inline documentation for operators first (as been suggested by @orta)
- [ ] RxSwift - optimized `just` and `from` operators

# Mid-term plans

- [ ] RxUnits - New project build on top of RxSwift that should enable adding `Units` to observables in similar fashion to units in Physics. It should enable writing entirely lockless code transparently with compile time guarantees of correctness. It would also enable compiler to prove properties about `Observable`s, for example, handling errors before binding to UI and making sure observe happens on UI thread, and make code more readable. It's relation with `RxCocoa` project is still unsure.
- [ ] RxObjC - New project built on top of RxSwift - Proof of concept is done, but waiting for compiler bugs to be solved :(. Still unsure will ObjC have powerful enough generics so we can do `RXObservable<Element>`.

# Long-term plans
- [ ] RxSwift, RxCocoa - Adding Linux support - looking for somebody with experience with multithreading in Linux 
- [ ] RxSomethingUndefined - trying to figure out can we use ReactNative "virtual dom" - at this point I don't know much about this
- [ ] RxSomethingUndefined - figuring out can we do something like http://cycle.js.org/
