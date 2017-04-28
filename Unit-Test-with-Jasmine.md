Jasmine is the testing framework used by Angular team. Therefore, it would be good to use it for testing our Angular project.

#### Structure

describe  
   beforeAll/afterAll
   beforeEach/afterEach
   it  
       expect  

**Pending/Focus**  

* xit  
* pending  

* fit  
* fdescribe

#### Matcher

```javascript
expect(actual).toBe(matcher);
```

* String  
* Existence  
* Object  
* Array  
* Custom  

#### Spy

* Track function invocation
* Parameter lists for all invocations
* Can call through
* Can call another function
* Can return arbitrary value
* Can throw Error

#### Mock the clock and Date

* setTimeout - setInterval  
* Set Date

#### Asynchronous

* Default timeout = 5 seconds
* Done