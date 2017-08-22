<p>In AngularJS, a service is a function, or object, that is available for, and limited to, your AngularJS application.AngularJS has about 30 built-in services.(location,http,timeout,interval)</p>

**Use the $location built-in service in a controller:**

    var app = angular.module('myApp', []);
    app.controller('customersCtrl', function($scope, $location) {
        $scope.myUrl = $location.absUrl();
    });

    var app = angular.module('myApp', []);
    app.controller('myCtrl', function($scope, $http) {
        $http.get("welcome.htm").then(function (response) {
            $scope.myWelcome = response.data;
        });
    });
    //Create a service named hexafy:

    app.service('hexafy', function() {
        this.myFunc = function (x) {
            return x.toString(16);
        }
    });
    app.controller('myCtrl', function($scope, hexafy) {
        $scope.hex = hexafy.myFunc(255);
    });
    //Use a Custom Service Inside a Filter
    app.filter('myFormat',['hexafy', function(hexafy) {
        return function(x) {
            return hexafy.myFunc(x);
        };
    }]);

    <!-- Code -->
    <ul>
    <li ng-repeat="x in counts">{{x | myFormat}}</li>
    </ul>

**$http is an AngularJS service for reading data from remote servers.**
<br>
Methods<br>
* delete()
* get()
* head()
* jsonp()
* patch()
* post()
* put()
<br>

    var app = angular.module('myApp', []);
    app.controller('myCtrl', function($scope, $http) {
        $http({
            method : "GET",
            url : "welcome.htm"
        }).then(function mySuccess(response) {
            $scope.myWelcome = response.data;
        }, function myError(response) {
            $scope.myWelcome = response.statusText;
        });
    }); 


<p>The response from the server is an object with these properties:</p>

* config the object used to generate the request.
* data a string, or an object, carrying the response from the server.
* headers a function to use to get header information.
* status a number defining the HTTP status.
* statusText a string defining the HTTP status.

<p>Tables</p>

    <table>
    <tr ng-repeat="x in names">
    <td ng-if="$odd" style="background-color:#f1f1f1">{{ x.Name }}</td>
    <td ng-if="$even">{{ x.Name }}</td>
    <td ng-if="$odd" style="background-color:#f1f1f1">{{ x.Country }}</td>
    <td ng-if="$even">{{ x.Country }}</td>
    </tr>
    </table> 


**AngularJS lets you create dropdown lists based on items in an array, or an object.**
<br>
If you want to create a dropdown list, based on an **object** or an array in AngularJS, you should use the ng-options directive<br>
**Dropdowns made with ng-options allows the selected value to be an object, while dropdowns made from ng-repeat has to be a string.**
<br>
Example1

    $scope.cars = [
    {model : "Ford Mustang", color : "red"},
    {model : "Fiat 500", color : "white"},
    {model : "Volvo XC90", color : "black"}
    ];

    <select ng-model="selectedCar" ng-options="x.model for x in cars">
    </select>

    <h1>You selected: {{selectedCar.model}}</h1>
    <p>Its color is: {{selectedCar.color}}</p>

Example 2(The Data Source as an Object)

    $scope.cars = {
        car01 : "Ford",
        car02 : "Fiat",
        car03 : "Volvo"
    }; 

    <!-- Using an object as the data source, x represents the key, and y represents the value: -->
    <select ng-model="selectedCar" ng-options="x for (x, y) in cars">
    </select>

    <h1>You selected: {{selectedCar}}</h1><!-- Displays Ford/Fiat/Volvo based on selection

Another Example

    $scope.cars = {
    car01 : {brand : "Ford", model : "Mustang", color : "red"},
    car02 : {brand : "Fiat", model : "500", color : "white"},
    car03 : {brand : "Volvo", model : "XC90", color : "black"}
    };

    <select ng-model="selectedCar" ng-options="y.brand for (x, y) in cars">
    </select>

    <h1>You selected: {{selectedCar.brand}}</h1>
    <h2>Model: {{selectedCar.model}}</h2>
    <h3>Color: {{selectedCar.color}}</h3>



**Note: header("Access-Control-Allow-Origin: *");//  to allow cross-site access.**
The ng-disabled directive binds AngularJS application data to the disabled attribute of HTML elements.

    <div ng-app="" ng-init="mySwitch=true">
    <p>
    <button ng-disabled="mySwitch">Click Me!</button>
    </p>
    <p>
    <input type="checkbox" ng-model="mySwitch">Button
    </p>
    <p>
    {{ mySwitch }}
    </p>
    </div> 

    <!--The ng-show directive shows or hides an HTML element.-->
    <div ng-app="">
    <p ng-show="true">I am visible.</p>
    <p ng-show="false">I am not visible.</p>
    </div> 

    <div ng-app="" ng-init="hour=13">
    <p ng-show="hour > 12">I am visible.</p>
    </div> 

    <div ng-app="">
    <p ng-hide="true">I am not visible.</p>
    <p ng-hide="false">I am visible.</p>
    </div> 

<p>You can add AngularJS event listeners to your HTML elements by using one or more of these directives:</p>

*     ng-blur
*     ng-change
*     ng-click
*     ng-copy
*     ng-cut
*     ng-dblclick
*     ng-focus
*     ng-keydown
*     ng-keypress
*     ng-keyup
*     ng-mousedown
*     ng-mouseenter
*     ng-mouseleave
*     ng-mousemove
*     ng-mouseover
*     ng-mouseup
*     ng-paste

<p>The event directives allows us to run AngularJS functions at certain user events.

An AngularJS event will not overwrite an HTML event, both events will be executed.</p>

    <div ng-app="myApp" ng-controller="myCtrl">
    <button ng-click="count = count + 1">Click me!</button>
    <p>{{ count }}</p>
    </div>
    <script>
    var app = angular.module('myApp', []);
    app.controller('myCtrl', function($scope) {
    $scope.count = 0;
    });
    </script> 

**You can pass the $event object as an argument when calling the function.**

    <div ng-app="myApp" ng-controller="myCtrl">
    <h1 ng-mousemove="myFunc($event)">Mouse Over Me!</h1>
    <p>Coordinates: {{x + ', ' + y}}</p>
    </div>
    <script>
    var app = angular.module('myApp', []);
    app.controller('myCtrl', function($scope) {
    $scope.myFunc = function(myE) {
        $scope.x = myE.clientX;
        $scope.y = myE.clientY;
    }
    });
    </script> 

Other Examples

    <form>
    Check to show a header:
    <input type="checkbox" ng-model="myVar">
    </form>

    <h1 ng-show="myVar">My Header</h1>
    <form>
    Pick a topic:
    <input type="radio" ng-model="myVar" value="dogs">Dogs
    <input type="radio" ng-model="myVar" value="tuts">Tutorials
    <input type="radio" ng-model="myVar" value="cars">Cars
    </form>
    <!-- The novalidate attribute is new in HTML5. It disables any default browser validation. -->
    <div ng-app="myApp" ng-controller="formCtrl">
    <form novalidate>
    First Name:<br>
    <input type="text" ng-model="user.firstName"><br>
    Last Name:<br>
    <input type="text" ng-model="user.lastName">
    <br><br>
    <button ng-click="reset()">RESET</button>
    </form>
    <p>form = {{user}}</p>
    <p>master = {{master}}</p>
    </div>

    <script>
    var app = angular.module('myApp', []);
    app.controller('formCtrl', function($scope) {
    $scope.master = {firstName: "John", lastName: "Doe"};
    $scope.reset = function() {
        $scope.user = angular.copy($scope.master);
    };
    $scope.reset();
    });
    </script> 


Validations

    <form name="myForm">
    <input name="myInput" ng-model="myInput" required>
    </form>

    <p>The input's valid state is:</p>
    <h1>{{myForm.myInput.$valid}}</h1> 

    <form name="myForm">
    <input name="myInput" ng-model="myInput" type="email">
    </form>

    <p>The input's valid state is:</p>
    <h1>{{myForm.myInput.$valid}}</h1> 

<p>Input fields have the following states:</p>

* $untouched The field has not been touched yet
* $touched The field has been touched
* $pristine The field has not been modified yet
* $dirty The field has been modified
* $invalid The field content is not valid
* $valid The field content is valid

<p>They are all properties of the input field, and are either true or false.
<br>
Forms have the following states:</p>

* $pristine No fields have been modified yet
* $dirty One or more have been modified
* $invalid The form content is not valid
* $valid The form content is valid
* $submitted The form is submitted

They are all properties of the form, and are either true or false.
<br>
Custom Validation

    <form name="myForm">
    <input name="myInput" ng-model="myInput" required my-directive>
    </form>

    <script>
    var app = angular.module('myApp', []);
    app.directive('myDirective', function() {
    return {
        require: 'ngModel',
        link: function(scope, element, attr, mCtrl) {
        function myValidation(value) {
            if (value.indexOf("e") > -1) {
            mCtrl.$setValidity('charE', true);
            } else {
            mCtrl.$setValidity('charE', false);
            }
            return value;
        }
        mCtrl.$parsers.push(myValidation);
        }
    };
    });
    </script>

     <input name="myName" ng-model="myName" required>
     <span ng-show="myForm.myName.$touched && myForm.myName.$invalid">The name is required.</span> 

* angular.lowercase() 	Converts a string to lowercase
* angular.uppercase() 	Converts a string to uppercase
* angular.isString() 	Returns true if the reference is a string
* angular.isNumber() 	Returns true if the reference is a number
<br>
<p>myTable.htm</p>

    <table>
    <tr ng-repeat="x in names">
    <td>{{ x.Name }}</td>
    <td>{{ x.Country }}</td>
    </tr>
    </table>

    <!-- MainCOde -->
    <body>

    <div ng-app="myApp" ng-controller="customersCtrl">
    <div ng-include="'myTable.htm'"></div>
    </div>

    <script>
    var app = angular.module('myApp', []);
    app.controller('customersCtrl', function($scope, $http) {
        $http.get("customers.php").then(function (response) {
            $scope.names = response.data.records;
        });
    });
    </script>


<p>By default, the ng-include directive does not allow you to include files from other domains.
To include files from another domain, you can add a whitelist of legal files and/or domains in the config function of your application</p>

**The ngRoute module helps your application to become a Single Page Application.**

    <body ng-app="myApp">

    <p><a href="#/!">Main</a></p>

    <a href="#!red">Red</a>
    <a href="#!green">Green</a>
    <a href="#!blue">Blue</a>

    <div ng-view></div>

    <script>
    var app = angular.module("myApp", ["ngRoute"]);
    app.config(function($routeProvider) {
        $routeProvider
        .when("/", {
            templateUrl : "main.htm"
        })
        .when("/red", {
            templateUrl : "red.htm"
        })
        .when("/green", {
            templateUrl : "green.htm"
        })
        .when("/blue", {
            templateUrl : "blue.htm"
        });
    });
    </script>
    </body>
<p>
To make your applications ready for routing, you must include the AngularJS Route module:
</p>

    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular-route.js"></script>

<p>Then you must add the ngRoute as a dependency in the application module::</p>
    
    var app = angular.module("myApp", ["ngRoute"]);

<p>
Your application needs a container to put the content provided by the routing.
This container is the ng-view directive.
</p>

    <div ng-view></div> 
    <ng-view></ng-view> 
    <div class="ng-view"></div> 
    var app = angular.module("myApp", ["ngRoute"]);
    app.config(function($routeProvider) {
        $routeProvider
        .when("/", {
            templateUrl : "main.htm"
        })
        .when("/london", {
            templateUrl : "london.htm",
            controller : "londonCtrl"
        })
        .when("/paris", {
            templateUrl : "paris.htm",
            controller : "parisCtrl"
        })
        .otherwise({
        template : "<h1>None</h1><p>Nothing has been selected</p>"
        });
    });
    app.controller("londonCtrl", function ($scope) {
        $scope.msg = "I love London";
    });
    app.controller("parisCtrl", function ($scope) {
        $scope.msg = "I love Paris";
    });

You can also use the otherwise method, which is the default route when none of the others get a match.