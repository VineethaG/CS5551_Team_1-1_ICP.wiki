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
<h4 align="justify">Task 1 is validating the credentials</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/code1.png"/>
<h4>Below is the home page</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/loginem.png"/>
<h4>When On clicking SignIn button, 'checkCredentials' method will be called. This method validates the Username & Password and redirects to TranslateActivity.</h4>
<h4>Below is the TranslateActivity page.</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/homeem.png"/>
<h4>We can translate the text given from one language to other langiage.  </h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/translateHomepage.png">
<h4>Added the Spinner for Input selected and Output selected languages. Spinner displays a dropdown menu with all other available values, from which the user can select a new one.</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/xmlcode.png">
<h4>Added the Array of strings in XML resource for both input language and output language</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/strings.xmlcode.png">
<h4>Coverted the selected value from spinner to string. Used hash map to convert the selected value to required codes. Converted codes are then passed to API.</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/translate.xmlcode.png">
<h4>On clicking logout button, "logout" function will be called and redirected to login page & starts as new task by removing stack back  </h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_ICP/blob/master/ICE%204/documentation/screenshots/logoutcode.png">
<h3>References:</h3>
<ul>
<li><b> API:</b> <a href="https://tech.yandex.com/translate/">https://tech.yandex.com/translate/</a></li>
<li><b>Hash Map:</b> <a href="https://stackoverflow.com/questions/3422388/android-get-value-from-hashmap">https://stackoverflow.com/questions/3422388/android-get-value-from-hashmap</a></li>
<li><b>Spinner:</b> <a href="https://developer.android.com/guide/topics/ui/controls/spinner">https://developer.android.com/guide/topics/ui/controls/spinner</a></li>
<li><b>Clearing the Activity Stack after logout:</b> <a href="http://sawchenko.net/blog/android/2014/02/04/Clearing-Activity-Stack/">http://sawchenko.net/blog/android/2014/02/04/Clearing-Activity-Stack/</a></li>
</ul>
<h4><b>Documnetation Link:</b><a href="https://drive.google.com/open?id=1SxwUXIggUXkM6h-gpEw2wJ60YNAlQC3N">https://drive.google.com/open?id=1SxwUXIggUXkM6h-gpEw2wJ60YNAlQC3N</a></h4>
<h4>1. Differentiate Linear, Framed, Relative & Constrained layout</h4>
<p><b>Relative Layout: </b>Positions of elements in the view are relative to each other. For example, We can set the element to bottom left or right of the view. </p>
<p><b>Linear Layout:</b> It aligns all children in single direction. Layout direction can be specified using android: orientation attribute</p>
<p><b>Constrained Layout:</b> This layout uses the constraints to determine the position of the element. A constraint represents a connection or alignment to another view, the parent layout, or an invisible guideline. It is like Relative layout but more flexible.</p>
<p><b>Framed Layout:</b> It is used to block an area to display the single item on the screen. We can multiple children like text view, image view to the framed layout. </p>

<h4>2. Differentiate implicit and explicit intent</h4>
<b>Explicit Intent: Explicit intents are used with in application to switch from one activity to other and pass the data from one to other activity. <b>
<pre>public void logout(View view) {
    Intent intent = new Intent(TranslateActivity.this, LoginActivity.class);
    intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
    intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK);
    startActivity(intent);</pre>
<b>Implicit Intent: It declares the action to perform like view, edit and get. </b>
<pre>Uri webpage = Uri.parse("http://www.android.com");
Intent webIntent = new Intent(Intent.ACTION_VIEW, webpage)</pre>

</body>
</html>