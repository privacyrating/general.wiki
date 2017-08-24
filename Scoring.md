Finding a way to describe how strong the privacy impact of an app is based on its permissions, was one of our main tasks. We assume that in a category with similar apps there are some permissions that are normal for this category and some that are not.

As an example, in a category containing camera and photo apps, all apps need the permission to access the camera and this would be a normal behavior and should weight less. But if there are some apps that are also needing access to the calendar and/or google analytics account then these would be very strange and such app would have a higher privacy impact.

In fact that some permissions are more critical than others We must take this into consideration.

We developed an algorithm to calculate a value from 0% to 100%, where 0% stands for really bad and 100% for really nice. This value is used in our app for a color gradient from green to red using the HSV color space.

You can find an explanation of this algorithm here:
* [score.pdf](https://github.com/privacyrating/general/blob/master/permissions/score.pdf) - newer algorithm
* [score_old.pdf](https://github.com/privacyrating/general/blob/master/permissions/score_old.pdf) - old algorithm

And our implementation here:
* [score.py](https://github.com/privacyrating/general/blob/master/permissions/score.py) - newer algorithm
* [score_old.py](https://github.com/privacyrating/general/blob/master/permissions/score_old.py) - old algorithm