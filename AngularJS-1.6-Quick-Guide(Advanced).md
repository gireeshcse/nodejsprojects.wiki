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





