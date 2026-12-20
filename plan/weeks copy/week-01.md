# Week 1 — Dart Fundamentals & Flutter Tooling

## Class 1 — Dart fundamentals (DartPad: dartpad.dev)
1. ++
  `main()`, `print`, string interpolation `'$name ${a + b}'`.
2. ++
`var` / `final` / `const`; types; type inference.
3. ++
 Null safety: `String?`, `?.`, `??`, `!`, `late`. Compare with Kotlin's `?:` and `!!`.
4. ++
  Functions: positional, optional `[]`, named `{required}` parameters, arrow `=>` syntax.
5. ++
  Control flow: `if`, `for`, `for-in`, `while`, `switch` expressions.
6. ++ 
  Classes: constructors, `this.` initialisers, named constructors, getters. Show both constructor styles:
   ```dart
   class Post {
     const Post({required this.author, required this.caption});
     final String author;
     final String caption;
   }
   ```
   The repo also uses the newer `const new({super.key})` form (see `lib/screens/tabs/home_tab.dart`). It means the same thing.
7. ++
Records and patterns: `(String, int) pair = ('likes', 42); final (label, count) = pair;`

**Exercises:** FizzBuzz; a `BankAccount` class that rejects withdrawals that would make the balance negative; a function that takes a `String?` and returns its length or 0.

## Class 2 — Flutter tooling
5.  Flutter DevTools (widget inspector).


## class User {
    const new({required this.firstName, required this.lastName});
    final String firstName;
    final String lastName;
    String get fullName => '$firstName $lastName';
    const User.guest():
    firstName='Guest',
    lastName='';
}
## void fuzzy() {
  for (int i; i<100; i++) {
    if (i%3==0 && i%5==0){
      print("FizzBuzz")
    }
    else if (i%3==0 ){
      print("Fizz)
    }
    else if (i%5==0 ){
      print("Buzz")
    }
    else: print(i)
  }
}
## fuzzy_python():
  for i in range(100):
    if i%3==0& and i%5==0:
      print("FizzBuzz")
    
    elif i%3==0:
      print("Fizz)
  
    elif i%5==0:
      print("Buzz")
    else: 
      print(i)
## class BankAccount{
  const new({required this.balance=0})
  float balance;
  void withdraw(float amount){
    if (this.balance<amount) {
      print("error")
    }
    else: balance-=amount;
  }
  void add(float amount){
    this.balance+=amount
  }
  get float getBalance => this.balance;
}