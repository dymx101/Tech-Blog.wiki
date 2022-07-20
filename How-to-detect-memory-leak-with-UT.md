### Introduction
Memory leak is a common mistake that every developer has made at least once, if not everyday.

Now we can hopefully prevent it to some extent, by adding leak check to our Unit Tests.

### Design
- `ObjectDeinitHooker`: A util class, which provide a static hook function, to hook a callback into the deinit of an object. It is uses objective-c associated object underneath.
- `TestLeakDetectable`: The protocol for any test case class to conform to, in order to gain the memory leak detection ability.
- `BaseLeakFreeSingleUnitTestCase`: The base test case class for single unit object memory detection (the sut of the test case), subclass from it to get memory leak detection ability with minimal effort.

### Show me the code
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