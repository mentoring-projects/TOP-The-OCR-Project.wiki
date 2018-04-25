The following pieces of code demonstrate how prototype works in JavaScript. First, let's create a function:

```js
function Car(model, color) {
    this.model = model;
    this.color = color;
}
```

Every function has a prototype object attached to it
```js
Car.prototype.wheels = 4; // We can add properties and methods to it

console.log("This is the prototype attached to Car:", Car.prototype)
```
Output:
```sh
$ This is the prototype attached to Car: Car { wheels: 4 }
```


Every time we create an instance of car, the reference to Car.prototype is copied to a \_\_proto\_\_ property of the instance
```js
var car1 = new Car("modelo 1", "amarelo");
console.log("car1.__proto__:", car1.__proto__);
console.log("car1.__proto__ === Car.prototype: ", car1.__proto__ === Car.prototype);
console.log("\n");
```
Output:
```sh
$ car1.__proto__: Car { wheels: 4 }
$ car1.__proto__ === Car.prototype:  true
```

All objects have a \_\_proto\_\_ property, with a reference to an object that it inherits from.
Since Car.prototype is an object it also has a \_\_proto\_\_ property:
```js
console.log("Car.prototype: ", Car.prototype);
console.log("Car.prototype.__proto__: ", Car.prototype.__proto__);
console.log("Car.prototype.__proto__.__proto__: ", Car.prototype.__proto__.__proto__);
```
Output:
```sh
$ Car.prototype:  Car { wheels: 4 }
$ Car.prototype.__proto__:  {}
$ Car.prototype.__proto__.__proto__:  null
```

All objects share this same prototype instance
```js
var car2 = new Car("modelo 2", "verde");
console.log("car2.__proto__ === car1.__proto__", car2.__proto__ === car1.__proto__);
```
Output:
```sh
$ car2.__proto__ === car1.__proto__ true
```

Modifying the prototype, modifies all objects that inherits from it.
```js
console.log(`Car 1 has ${car1.wheels} wheels`);
console.log(`Car 2 has ${car2.wheels} wheels`);
console.log("\n");

console.log("Updating wheels in Car.prototype\n")
Car.prototype.wheels = 3;

console.log(`Car 1 now has ${car1.wheels} wheels`);
console.log(`Car 2 now has ${car2.wheels} wheels`);
console.log("\n");
```
Output:
```sh
$ Car 1 has 4 wheels
$ Car 2 has 4 wheels
$
$ Updating wheels in Car.prototype
$
$ Car 1 now has 3 wheels
$ Car 2 now has 3 wheels
```

When we reference car1.wheels we are not referencing a property of car1 itself, but one of its prototype
```js
console.log("Is 'wheels' a property of car1? ", car1.hasOwnProperty("wheels"));
console.log("Is 'wheels' a property of car1.__proto__? ", car1.__proto__.hasOwnProperty("wheels"));
console.log("\n");
```
Output:
```sh
$ Is 'wheels' a property of car1?  false
$ Is 'wheels' a property of car1.__proto__?  true
```

What happens is, when node engine tries to resolve car1.wheels, it first checks car1 object, if it finds it there, its value is returned, otherwise, it checks car1.__proto__, if it fails to find it in there too, it goes to car1.__proto__.__proto__, and so on, until it reaches a prototype that has no __proto__.

Based on that we can create inheritance by adding objects to the prototype chain:

```js
function Vehicle(wheels){
    this.wheels = wheels
}
function Motorcycle(model, color){
    this.model = model;
    this.color = color;
}
function Car(model, color) {
    this.model = model;
    this.color = color;
}

Car.prototype = new Vehicle(4);
Motorcycle.prototype = new Vehicle(2);

var car1 = new Car("modelo 1", "amarelo");
var moto1 = new Motorcycle("modelo moto 1", "laranja");

console.log("The number of wheels of car1 is:", car1.wheels);
console.log("The number of wheels of moto1 is:", moto1.wheels);
console.log("Is car1 an instance of Vehicle? ", car1 instanceof Vehicle);
```
Output:
```sh
$ The number of wheels of car1 is: 4
$ The number of wheels of moto1 is: 2
$ Is car1 an instance of Vehicle?  true
```

Searching online I found that recently the above notation has changed to:
```js
function Vehicle(wheels){
    this.wheels = wheels
}
function Motorcycle(model, color){
    Vehicle.call(this, 2);
    this.model = model;
    this.color = color;
}
function Car(model, color) {
    Vehicle.call(this, 4);
    this.model = model;
    this.color = color;
}

Car.prototype = Object.create(Vehicle.prototype);
Motorcycle.prototype = Object.create(Vehicle.prototype);
```

In the first example, declaring Car.prototype actually runs Vehicle constructor, that is undesirable when we are defining objects (we don't want to execute code when we are defining objects)
In the second, an object is created copying the prototype of Vehicle to the prototype of a new object, also, Vehicle constructor is copied to the new object's constructor, no calls are made, the vehicle constructor is only called when you call the car constructor.
