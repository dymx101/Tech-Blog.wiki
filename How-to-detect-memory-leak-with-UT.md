### Introduction
Memory leak is a common mistake that every developer has made at least once, if not everyday.

Now we can hopefully prevent it to some extent, by adding leak check to our Unit Tests.

### Design & Implementation
- `ObjectDeinitHooker`: A util class, which provide a static hook function, to hook a callback into the deinit of an object. It is uses objective-c associated object underneath.

```
import Foundation

fileprivate var deinitCallbackKey = "deinitCallbackKey"

/// Hook callbacks into object's deinit function
enum ObjectDeinitHooker {
  /// hook on object deinit call.
  /// - Parameter forObject: the object to be hooked.
  /// - Parameter callback: the closure which wil be called when deinit is called on the object.
  static func hook(forObject object: AnyObject,
                   callback: @escaping () -> Void) {
    let callbacksHolder = getDeinitCallbacksHolder(forObject: object)
    callbacksHolder.addCallback(callback)
  }

  static fileprivate func getDeinitCallbacksHolder(forObject object: AnyObject) -> DeinitCallbacksHolder {
    if let deinitCallback = objc_getAssociatedObject(object, &deinitCallbackKey) as? DeinitCallbacksHolder {
      return deinitCallback
    } else {
      let deinitCallback = DeinitCallbacksHolder()
      objc_setAssociatedObject(object, &deinitCallbackKey, deinitCallback, .OBJC_ASSOCIATION_RETAIN_NONATOMIC)
      return deinitCallback
    }
  }
}

@objc fileprivate class DeinitCallbacksHolder: NSObject {
  private var callbacks: [() -> Void] = []

  func addCallback(_ callback: @escaping () -> Void) {
    callbacks.append(callback)
  }

  deinit {
    callbacks.forEach({ $0() })
  }
}
```

- `TestLeakDetectable`: The protocol for any test case class to conform to, in order to gain the memory leak detection ability.

```
import Foundation
import XCTest

/// Detect memory leaks of unit test objects,
/// to support leak detection for a test case class, just conform to this protocol.
/// Example of usage:
/// ```
///   final class ExampleUnitTests: XCTestCase, TestLeakDetectable {
///     // Step1: specify the targets for leak check.
///     func targetsForLeakTest() -> [AnyObject] { [target1, target2...] }
///
///     // Step2: implement logic to release targets before leak test.
///     func releaseTargetsBeforeLeakTest() {
///       target1 = nil
///       target2 = nil
///     }
///
///     // Step3: override `tearDown()` function, to call the `performLeakTest()`.
///     override func tearDown() {
///       performLeakTest()
///       super.tearDown()
///     }
///
///     func testSomething() {
///       // Start your test
///     }
/// ```
/// Or if you only care about just single sut, the simpler solution is to use `BaseLeakFreeSingleUnitTestCase`.

public protocol TestLeakDetectable {
  /// The objects to be checked for memory leaks.
  func targetsForLeakTest() -> [AnyObject]
  /// To release the references to the objects, before leak test.
  func releaseTargetsBeforeLeakTest()
}

extension TestLeakDetectable where Self: XCTestCase {
  /// perform leak test, do not overwrite it.
  public func performLeakTest() {
    guard !targetsForLeakTest().isEmpty else { return }

    // Given
    var targets = targetsForLeakTest()
    var deinitCalls = Array(repeating: false, count: targets.count)

    // When
    for (index, target) in targets.enumerated() {
      ObjectDeinitHooker.hook(forObject: target) {
        deinitCalls[index] = true
      }
    }

    // Release targets for leak test
    targets = []
    releaseTargetsBeforeLeakTest()

    // Then
    XCTAssertFalse(deinitCalls.contains(false), "All leak test targets should be released.")
  }
}
```

- `BaseLeakFreeSingleUnitTestCase`: The base test case class for single unit object memory detection (the sut of the test case), subclass from it to get memory leak detection ability with minimal effort.

```
import Foundation
import XCTest

/// Detect memory leak for single test object.
/// Example of usage:
/// ```
///  // What you need to do is just to subclass from `BaseLeakFreeSingleUnitTestCase`
///  final class ExampleUnitTest: BaseLeakFreeSingleUnitTestCase<ExampleClass> {
///    func testSomething {
///      // before using sut, initialize it
///      sut = ExampleClass()
///      ...
///      sut.doSomething()
///    }
///  }
/// ```
open class BaseLeakFreeSingleUnitTestCase<Sut: AnyObject>: XCTestCase, TestLeakDetectable {
  public var sut: Sut!

  // MARK: - TestLeakDetectable
  public func targetsForLeakTest() -> [AnyObject] { (sut != nil) ? [sut] : [] }
  public func releaseTargetsBeforeLeakTest() { sut = nil }

  open override func tearDown() {
    performLeakTest()
    super.tearDown()
  }
}
```

### How to use?
- The simple way
`TLDR Just subclass from BaseLeakFreeSingleUnitTestCase, and you are done.`
1. The base class has declared a generic sut, so do not declare it again (would be an issue if you do).
1. Derive from BaseLeakFreeSingleUnitTestCase with a concrete type, of which you will create the instance (Eg. the ExampleClass in the example code below).
1. Initialise the sut in either setUp() function, or your test function to start test.
1. Leak will be detected, when any test function completes and is tearing down.

```
final class ExampleUnitTest: BaseLeakFreeSingleUnitTestCase<ExampleClass> {
  func testSomething {
  // before using sut, initialize it
  sut = ExampleClass()
 // ...
 sut.doSomething()
 }
}
```