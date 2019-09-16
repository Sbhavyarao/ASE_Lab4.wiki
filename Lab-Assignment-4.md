# Objective:
Create an ionic mobile application using ionic, HTML, CSS and Bootstrap with Unit test cases using Karma and jasmine.
1. Created Login , Registration, Home, emotiondetection, movieclub pages and written unit test cases.
2. Used 'uclassify' and 'themoviedb' for emotion detection and movie info APIs.
# Features:
* User can register using register page. Added form validations and alert messages. 
* User can log-in once he/she enters the valid details. If not error messages were shown.
* User can select the features like Sentiment Analysis or the Movies info.
* Here 'uclassify' API will give the sentiment Analysis based on user given info.
* Here 'themoviedb' API will give the movies info based on the user search keyword.
# Implementation:

1) Created an ionic project in WebStorm IDE using side menu template. By default, “app” component will be created. Also created 3 pages home, register, login.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/components.PNG)

2) Created input tags and added form validations with corresponding messages.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/inputtags.PNG)

3) Used alert and toaster components in ionic to display the error and success messages.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/alerts.PNG)

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/toast.PNG)


4) Used ‘themoviedb’ API to  get the movie details

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/API_2.PNG)

5) Used ‘uclassify’ Api for semantic analysis based on the entered sentence or word.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/API_1.PNG)


6) Wrote a few unit test cases using jasmine ,karma.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/test_1_2.PNG)


![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/test3.PNG)


![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/test4.PNG)


# Design:

1) Created ionic menu bar using ionic templates.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/1.PNG)

2) By default login page will be shown to the user.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/2.PNG)

3) If the user doesn’t have any account he can register using register link which will navigate to the registration page.


![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/5.PNG)

4) Added form validation to display errors.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/3.PNG)


5) If the user enters wrong details added alert message.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/4.PNG)


6) Added ionic toaster to display successful registration. After registration user will be redirected to login page.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/Capture.PNG)


7) Once the user enters the correct details(we have hardcoded) home page will be shown.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/11.PNG)

8) Sentiment analysis button will redirect to emotion detection page. Where user can enter a sentence or word and get the details related to that.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/6.PNG)

9) Display will be shown based on positive and negative sentences. Used progress bar to show how much positive or negative.


![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/7.PNG)


![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/8.PNG)


10) When the user clicks on the movie club button in home page ,user will be redirected to movie club page . User can enter any movie name and get the movie details like poster, release date, overview.

![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/9.PNG)


![](https://github.com/Sbhavyarao/ASE_lab4/blob/master/images/10.PNG)


# References:
1) https://www.w3schools.com/
2) https://www.themoviedb.org/documentation/api/
3) https://www.uclassify.com/browse/uclassify/sentiment
4) https://angular.io/guide/form-validation
5) https://getbootstrap.com/docs/4.0/getting-started/introduction/

# Conclusion:
• We got an idea about Ionic applications and explored various ionic components.















