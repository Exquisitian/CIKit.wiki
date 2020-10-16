**Table of Contents**
- [For StringProtocols](#for-stringprotocols)
  * [Replacing](#replacing)
  * [Triming](#triming)
- [For Numerics and Comparable](#for-numerics-and-comparable)
  * [Within](#within)
  * [Positive](#positive)
  * [NonNegative](#nonnegative)
  * [Negative](#negative)
  * [NonPositive](#nonpositive)

***
Property wrapper is a very useful and convenient tool to attach additional logics to a given value, and CIKit comes with many predefined and useful PropertyWrappers as introduced here.


# For StringProtocols

## Replacing

`@Replacing` helps to remove the occurrences of any character in a given `CharacterSet` from either a given `String` or `SubString`. 

```Swift
// The occurrences of any letter in the String will be replaced by "?".
@Replacing(.letter, with: Character("?")) var phoneNumber = ""

phoneNumber = "(000)" // phoneNumber is set to "(000)"

phoneNumber = "000-1ey5b78" // phoneNumber is set to "000-1??5?78"
```
If you don't specify which character to be replaced with, then the occurrences of any letter will be removed from the String.

```Swift
// The occurrences of any letter in the String will be removed.
@Replacing(.letter) var phoneNumber = ""

phoneNumber = "(000)" // phoneNumber is set to "(000)"

phoneNumber = "000-exqui1234tian5678" // phoneNumber is set to "000-12345678"
```

## Trimming

`@Triming` helps to remove occurrences in a given `CharacterSet` on both ends of a `String` or `Substring`. It works exactly the same as `String`'s function `trimmingCharacters(in:)` except you don't have to call it every time when you assign a new value to the string.

```Swift
// The occurrences of any white spaces in both ends of the String will be removed.
@Triming(.whitespaces) var emailAddress = ""

emailAddress = "abc@me.com" // emailAddress is set to "abc@me.com"

emailAddress = " 123@number.com   " // phoneNumber is set to "123@number.com"
```

# For Numerics and Comparable

## Within

`@Within`, accepts a `ClosedRange` struct as its argument, is a property wrapper that gurantees a Comparable value falls in a specific range. Below are some examples:

```Swift

@Within(range: 0...14) var pH: Double = 7.0 

// If a number within the given range is assigned to pH, then pH is set to that value.
pH = 10.5 // pH is 10.5

// Otherwise, pH will be set to the lower or uppwerbound of the given range accordingly.
pH = -7.1 // pH is set to 0
pH = 17 // pH is set to 14.0
```


## Positive

The property wrapper `@Positive` works for values that confroms to both signedNumeric and Comparable (e.g. `Int`, `Int16`, `Double`, `Float`, etc.). It helps to gurantee the give value is always greater than zero. 

```Swift
// The Int num will always be greater than zero.
@Positive var num: Int = 1

// If a positive Int is assigned to num, then num is set to that value.
num = 10 // num is 10

// If a negative Int is assigned to num, then num is set to the magnitude of that value.
num = -3 // num is 3

// If zero is assigned to num, then num is set to 1.
num = 0 // num is 1
```

## NonNegative

The property wrapper `@NonNegative` works exactly like `@Positive` except it allows the value to be set to zero.


## Negative 

The property wrapper `@Negative` is very similiar to `@Positive` except that it gurantee the give value is always less than zero. 

```Swift
// The Int num will always be less than zero.
@Negative var num: Int = -1

// If a negative Int is assigned to num, then num is set to that value.
num = -7 // num is -1

// If a positive Int is assigned to num, then num is set to the negation of that value.
num = 14 // num is -14

// If zero is assigned to num, then num is set to -1.
num = 0 // num is -1
```

## NonPositive
The property wrapper `@NonPositive` works exactly like `@Negative` except it allows the value to be set to zero.
