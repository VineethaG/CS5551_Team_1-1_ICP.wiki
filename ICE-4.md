<!DOCTYPE html>
<html>
<body>
<header>
<pre>Name: Vineetha Gummadi
Class Id: 15
Mail ID: vgk9k@mail.umkc.edu</pre>
</header>
<h3> Objective:</h3>
<p align="justify">The objective of this exercise is to understand the Android programming, XML files for View, Intent to use with startActivity to launch/redirect Activity. </p>
<h3>Approach</h3>
<p align="justify">We have designed the language translation application using <a href="https://translate.yandex.com/developers/keys">Yandex API</a> in Android Studio</p>
<p align="justify">Task 1 is validating the credentials</p>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/code1.png"/>
<p>Below is the home page</p>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/loginem.png"/>
<p>When On clicking SignIn button, 'checkCredentials' method will be called. This method validates the Username & Password and redirects to TranslateActivity.</p>
<p>Below is the TranslateActivity page.</p>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/homeem.png">
<br/>
<br/>
<p>Enter State Code and City Name and click on Show Weather button. Weather details will be shown as below</p>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/documentation/Screenshots/weatherDetails.png"/>
<h3> Code Snippet</h3>

<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/documentation/Screenshots/scriptCodeSnippet.png"><br/>

<h4> We get the data from API using 'GET' request on success of request. </h4>

<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/documentation/Screenshots/scriptCodeSnippet1.png"><br/>

<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/documentation/Screenshots/htmlCodeSnippet.png"><br/>
Used ng-show directive to display if the length of the data is greater than zero(i.e data is present in JSON). ng-repeat directive to display each hour and 'limitTo' to limit the number of hours to 5. Displayed the required weather details.</h4>
<h4>Validating the conditions if State code/City name or Invalid data entered</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/documentation/Screenshots/scriptCodeSnippet2.png"><br/>
<h4>If state code/city name are null or empty, error message will be shown.</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/documentation/Screenshots/State_Code_error.png">
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/documentation/Screenshots/City_name_error.png">

<h4>If state code/city name are Invalid</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/documentation/Screenshots/details_not_foundError.png"></br>

Source Code:
<a src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/source/WeatherApplication.html">
https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%202/source/WeatherApplication.html
</a>

<h4>References:<h4>
<ul>
<li>https://www.w3schools.com/angular/ng_ng-repeat.asp</li>
<li>https://jsfiddle.net/meghanagabhushan/t0fn3a6h/</li>
</ul>
</body>
</html>