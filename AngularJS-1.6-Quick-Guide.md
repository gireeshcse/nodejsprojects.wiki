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
