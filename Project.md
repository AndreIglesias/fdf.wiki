* # 1st Step: Read map and allocate values in a structure

* # 2nd Step: Know algorithm to draw a line: Algorithm of bresenham

* # 3rd Step: How to make a rotation: Matrices
In order to create the isometric image, we will need some more concepts about Rotation matrix
![rotation_matrix](https://www.google.com/searchq=rotation+matrix&client=ubuntu&hs=kFe&channel=fs&source=lnms&tbm=isch&sa=X&ved=2ahUKEwj5zYnClKzyAhVUOs0KHYljAVgQ_AUoAXoECAEQAw#imgrc=6UsslNI2H8sJIM)

Using this concept about the length of each part of the triangle, we can conclude this rotation Matrix equation

![first](https://wikimedia.org/api/rest_v1/media/math/render/svg/fe4ee3f1ce8e028da5bd4219c9dc7fc2216543e4)

![second](https://wikimedia.org/api/rest_v1/media/math/render/svg/76cd56d49699c53e95cee42a40b340e0a167e078)

```
0m = 60;
x1 = x0*cos(0m) - y0*sin(0m);
y1 = x0*cos(0m) + y0*sin(0m) - z;
```
If we want to pass to radians: we need to multiply * pi/180 using the library math:
`0m*(M_PI/180)`

* # 4th Step: Minilibx library to render