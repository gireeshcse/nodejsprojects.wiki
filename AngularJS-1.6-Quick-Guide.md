**The ng-app directive defines an AngularJS application.**<br>
**The ng-model directive binds the value of HTML controls (input, select, textarea) to application data.**<br>
**The ng-bind directive binds application data to the HTML view.**<br>

    <div ng-app="">
      <p>Name: <input type="text" ng-model="name"></p>
      <p ng-bind="name"></p>
    </div>

<p>The ng-init directive initializes AngularJS application variables.</p>

    <div ng-app="" ng-init="firstName='John'">

    <p>The name is <span ng-bind="firstName"></span></p>

    </div>

<p>You can use data-ng-, instead of ng-, if you want to make your page HTML valid.</p>
<p>AngularJS expressions are written inside double braces: {{ expression }}.<br>
AngularJS will "output" data exactly where the expression is written:</p>

    <p>My first expression: {{ 5 + 5 }}</p>

<p>AngularJS expressions bind AngularJS data to HTML the same way as the ng-bind directive.</p>

    <div ng-app="">
      <p>Name: <input type="text" ng-model="name"></p>
      <p>{{name}}</p>
    </div>

<p>AngularJS modules define AngularJS applications.<br>
AngularJS controllers control AngularJS applications.<br>
The ng-app directive defines the application, the ng-controller directive defines the controller.</p>

    <div ng-app="myApp" ng-controller="myCtrl">

    First Name: <input type="text" ng-model="firstName"><br>
    Last Name: <input type="text" ng-model="lastName"><br>
    <br>
    Full Name: {{firstName + " " + lastName}}

    </div>

    <script>
    var app = angular.module('myApp', []);
    app.controller('myCtrl', function($scope) {
    	$scope.firstName= "John";
        $scope.lastName= "Doe";
    });
    </script>

<p>AngularJS objects are like JavaScript objects:</p>

    <div ng-app="" ng-init="person={firstName:'John',lastName:'Doe'}">

    <p>The name is {{ person.lastName }}</p>

     </div>
     <!-- Another Example using arrays -->
     <div ng-app="" ng-init="points=[1,15,19,2,40]">

     <p>The third result is {{ points[2] }}</p>
     </div>

<p>
Like JavaScript expressions, AngularJS expressions can contain literals, operators, and variables.<br>

Unlike JavaScript expressions, AngularJS expressions can be written inside HTML.<br>

**AngularJS expressions do not support conditionals, loops, and exceptions, while JavaScript expressions do.** <br>

AngularJS expressions support filters, while JavaScript expressions do not.
</p>
**AngularJS has a set of built-in directives which you can use to add functionality to your application.**
In addition we can use the module to add our own directives to your applications:

    <div ng-app="myApp" my-test-directive></div>
    <script> 
    var app = angular.module("myApp", []);
    app.directive("myTestDirective", function() {
        return {
            template : "I was made in a directive constructor!"
        };
    });
    </script>

<p>It is common in AngularJS applications to put the module and the controllers in JavaScript files.(myApp.js,myCtrl.js).<br>
**Global functions should be avoided in JavaScript. They can easily be overwritten or destroyed by other scripts.** <br>

**AngularJS modules reduces this problem, by keeping all functions local to the module.** <br>
** it is recommended that you load the AngularJS library either in the head tag or at the start of the body tag.**
</p>
**The ng-repeat directive repeats an HTML element:**

    <div ng-app="" ng-init="names=['Jani','Hege','Kai']">
      <ul>
        <li ng-repeat="x in names">
          {{ x }}
        </li>
      </ul>
    </div>
    <!-- another Example -->
    <div ng-app="" ng-init="names=[
    {name:'Jani',country:'Norway'},
    {name:'Hege',country:'Sweden'},
    {name:'Kai',country:'Denmark'}]">

    <ul>
      <li ng-repeat="x in names">
        {{ x.name + ', ' + x.country }}
      </li>
    </ul>
    </div>

<p>Normally, you will not use ng-init. You will use a controller or module instead.</p>

    <!-- New Directive -->
    <body ng-app="myApp">
    <w3-test-directive></w3-test-directive>
    <script>
    var app = angular.module("myApp", []);
    app.directive("w3TestDirective", function() {
        return {
            template : "<h1>Made by a directive!</h1>"
        };
    });
    </script>
    </body>
    <!-- Ways of defining directives -->
    <!-- directive: w3-test-directive -->
    <div class="w3-test-directive"></div>
    <div w3-test-directive></div>
    <w3-test-directive></w3-test-directive>

<p>You can restrict your directives to only be invoked by some of the methods.<br>
E for Element name<br>
A for Attribute<br>
C for Class<br>
M for Comment<br>
Example
</p>

    return {
            restrict : "A",
            template : "<h1>Made by a directive!</h1>"
        };


**Two-Way Binding**

    <div ng-app="myApp" ng-controller="myCtrl">
        Name: <input ng-model="name">
        <h1>You entered: {{name}}</h1>
    </div>

The ng-model directive can provide type validation for application data (number, e-mail, required):

    <form ng-app="" name="myForm">
        Email:
        <input type="email" name="myAddress" ng-model="text">
        <span ng-show="myForm.myAddress.$error.email">Not a valid e-mail address</span>
    </form>

<p>In the example above, the span will be displayed only if the expression in the ng-show attribute returns true.</p>
**The ng-model directive can provide status for application data (invalid, dirty, touched, error):**

    {{myForm.myAddress.$valid}} true, if the value meets all criteria
    {{myForm.myAddress.$dirty}}  true, if the value has been changed
    {{myForm.myAddress.$touched}}  true, if  the field has been in focus

The ng-model directive adds/removes the following classes, according to the status of the form field:
* ng-empty
* ng-not-empty
* ng-touched
* ng-untouched
* ng-valid
* ng-invalid
* ng-dirty
* ng-pending
* ng-pristine

<p>Another Databinding Example </p>

    <div ng-app="myApp" ng-controller="myCtrl">
        <h1 ng-click="changeName()">{{firstname}}</h1>
    </div>
    <script>
    var app = angular.module('myApp', []);
    app.controller('myCtrl', function($scope) {
        $scope.firstname = "John";
        $scope.changeName = function() {
            $scope.firstname = "Nelly";
        }
    });
    </script>

<p>Controller Example with a function</p>

    <div ng-app="myApp" ng-controller="personCtrl">
    First Name: <input type="text" ng-model="firstName"><br>
    Last Name: <input type="text" ng-model="lastName"><br>
    <br>
    Full Name: {{fullName()}}
    </div>
    <script>
    var app = angular.module('myApp', []);
    app.controller('personCtrl', function($scope) {
        $scope.firstName = "John";
        $scope.lastName = "Doe";
        $scope.fullName = function() {
            return $scope.firstName + " " + $scope.lastName;
        };
    });
    </script>

<p>Another Example of Defining Controller </p>

    //In File namesController.js
    angular.module('myApp', []).controller('namesCtrl', function($scope) {
        $scope.names = [
            {name:'Jani',country:'Norway'},
            {name:'Hege',country:'Sweden'},
            {name:'Kai',country:'Denmark'}
        ];
    });
    <!-- Main File -->
    <div ng-app="myApp" ng-controller="namesCtrl">
    <ul>
      <li ng-repeat="x in names">
        {{ x.name + ', ' + x.country }}
      </li>
    </ul>
    </div>
    <script src="namesController.js"></script>

<p>
The scope is the binding part between the HTML (view) and the JavaScript (controller).<br>
The scope is an object with the available properties and methods.<br>
The scope is available for both the view and the controller.<br>
When dealing with the ng-repeat directive, each repetition has access to the current repetition object
</p>
**All applications have a $rootScope which is the scope created on the HTML element that contains the ng-app directive.**  

    <body ng-app="myApp">
    <p>The rootScope's favorite color:</p>
    <h1>{{color}}</h1>
    <div ng-controller="myCtrl">
        <p>The scope of the controller's favorite color:</p>
        <h1>{{color}}</h1>
    </div>
    <p>The rootScope's favorite color is still:</p>
    <h1>{{color}}</h1>
    <script>
    var app = angular.module('myApp', []);
    app.run(function($rootScope) {
        $rootScope.color = 'blue';
    });
    app.controller('myCtrl', function($scope) {
        $scope.color = "red";
    });
    </script>
    </body>  

<p>AngularJS provides filters to transform data:

**currency** Format a number to a currency format.<br>
**date** Format a date to a specified format.<br>
**filter** Select a subset of items from an array.<br>
**json** Format an object to a JSON string.<br>
**limitTo **Limits an array/string, into a specified number of elements/characters.<br>
**lowercase** Format a string to lower case.<br>
**number** Format a number to a string.<br>
**orderBy** Orders an array by an expression.<br>
**uppercase** Format a string to upper case.<br>
</p>

    <li ng-repeat="x in names | orderBy:'country'">
        {{ x.name + ', ' + x.country }}
      </li>

**Syntax for Currency**

    {{ number | currency : symbol : fractionsize }}

<p>The filter filter selects a subset of an array.
The filter filter can only be used on arrays, and it returns an array containing only the matching items.</p>

    <div ng-app="myApp" ng-controller="namesCtrl">
    <p><input type="text" ng-model="test"></p>
    <ul>
      <li ng-repeat="x in names | filter : test">
        {{ x }}
      </li>
    </ul>
    </div>

<p>
By adding the ng-click directive on the table headers, we can run a function that changes the sorting order of the array
</p>

    <div ng-app="myApp" ng-controller="namesCtrl">

    <table border="1" width="100%">
    <tr>
        <th ng-click="orderByMe('name')">Name</th>
        <th ng-click="orderByMe('country')">Country</th>
    </tr>
    <tr ng-repeat="x in names | orderBy:myOrderBy">
        <td>{{x.name}}</td>
        <td>{{x.country}}</td>
    </tr>
    </table>

    </div>

    <script>
    angular.module('myApp', []).controller('namesCtrl', function($scope) {
    $scope.names = [
        {name:'Jani',country:'Norway'},
        {name:'Carl',country:'Sweden'},
        {name:'Margareth',country:'England'},
        {name:'Hege',country:'Norway'},
        {name:'Joe',country:'Denmark'},
        {name:'Gustav',country:'Sweden'},
        {name:'Birgit',country:'Denmark'},
        {name:'Mary',country:'England'},
        {name:'Kai',country:'Norway'}
    ];
    $scope.orderByMe = function(x) {
        $scope.myOrderBy = x;
    }
    });
    </script>

<p>Custom Filter(This filter, called "myFormat", will uppercase every other character.)</p>

    app.filter('myFormat', function() {
        return function(x) {
            var i, c, txt = "";
            for (i = 0; i < x.length; i++) {
                c = x[i];
                if (i % 2 == 0) {
                    c = c.toUpperCase();
                }
                txt += c;
            }
            return txt;
        };
    });






     