<!DOCTYPE html>
<html>
<body>
<header>
<pre>Name: Vineetha Gummadi
Class Id: 15
Mail ID: vgk9k@mail.umkc.edu</pre>
</header>
<h3> Objective:</h3>
<h4>To display the user's current location, Marker on map along with the coordinate details.</h4>
<h3> Approach:</h3>
<h4>Used Location services <a href="https://developer.android.com/guide/topics/location/">https://developer.android.com/guide/topics/location/</a> & </h4>
<h4>Geocoder <a href="https://developer.android.com/reference/android/location/Geocoder">https://developer.android.com/reference/android/location/Geocoder</a></h4>
<h4>Generated the Key and added in 'gradle.properties'</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%205/documentation/screenshots/API%20key.png"><br>
<h6>'gradle.properties'</h6>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%205/documentation/screenshots/changedAPI.png"><br><br><h6>'AndroidManifest.xml'</h6>
<p>Gradle copies the API key into the app's Android manifest.</p>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%205/documentation/screenshots/apiKey%40manifestfile.png"><br>
<h6>The app's build.gradle file contains the following line, which maps the string google_maps_key in the manifest to the gradle property GOOGLE_MAPS_API_KEY:</h6>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%205/documentation/screenshots/stringAPI.png">
<h6>Fragment is to  act as a container for the map and to provide access to the GoogleMap object. </h6>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%205/documentation/screenshots/fragment.png">
<h5>Code to display the location, Latitude, Logitude. </h5>
<p><strong>LocationMAnager</strong> class provides access to the device location services. <strong>getLastKnownLocation</strong> returns a Location indicating the data from the last known location fix obtained from the GPS provider. <strong>Geocoder</strong> class is the process of transforming a street address or other description of a location into a (latitude, longitude) coordinate. <strong>getFromLocation:</strong> returns an array of Addresses that are known to describe the area immediately surrounding the given latitude and longitude.</p>


</h6>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%205/documentation/screenshots/getDevicelocation.png">
<h5>Output: </h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%205/documentation/screenshots/output.png">
<p>Note: I run the application in Android Virtual Device. So, It did not show the correct location. </p>
<h4>References: </h4>
<ul>
<li><b> To display the location address and To use Geocoder:</b> <a href="https://developer.android.com/training/location/display-address">https://developer.android.com/training/location/display-address</a></li>
<li><b>Source Code to get the current place detials on map</b> <a href="https://developers.google.com/maps/documentation/android-sdk/current-place-tutorial">https://developers.google.com/maps/documentation/android-sdk/current-place-tutorial</a></li>
</ul>
<h4>Video link: <a href="https://www.youtube.com/watch?v=PdR9j4HRTyg&t=74s">https://www.youtube.com/watch?v=PdR9j4HRTyg&t=74s</a></h4>
</body>
</html>