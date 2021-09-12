* # 1st Step: Read map and allocate values in a structure

To test if the structure is properly allocated, we need to test this:
```
while (i < fdf->mapy)
{
	j = 0;
	while (j < fdf->mapx)
	{
		printf("%3ld", fdf->map[i][j].z);
		j++;
	}
	printf("\n");
	i++;
}
```

* # 2nd Step: Know algorithm to draw a line: Algorithm of bresenham
![image](https://media.geeksforgeeks.org/wp-content/uploads/BresenhamLine.png)

**Goal**
The strategy is to draw pixel per pixel and render or allocate in `data image`(manually or with `mlx_pixel_put` like the next part of code) using `mlx_get_data_addr(fdf->mlx.img, &fdf->img.bpp, &fdf->img.size, &fdf->img.endian);` to the, render

*** First version:
```
/*
** diff_x: distance that x need to advance
** diff_y: distance that y need to advance
*/
void    bresenham_alg_plot(t_pixel *origin, t_pixel *dest, t_fdf *fdf)
{
    float   diff_x;
    float   diff_y;
    int     max;

/* testing part */
	origin->x = 10;
	origin->y = 10;
	dest->x = 100;
	dest->y = 100;
/* end of the test */

    diff_x = dest->x - origin->x; // number of steps of x
    diff_y = dest->y - origin->y; // number of steps of y
/* we need to advance pixel per pixel, so we need to calculate the max number and make a division */
    max = max_calculator(module(diff_x), module(diff_y));
    diff_x /= max;
    diff_y /= max;
/* Now, we need to loop it until Xo = Xf */
    while ((int)(origin->x - dest->x) || (int)(origin->y - dest->y))
    {
        mlx_pixel_put(fdf->mlx, fdf->win, origin->x, origin->y, 0xffffff);
        origin->x += diff_x;
        origin->y += diff_y;
    }
}
```

```
void    bresenham_alg_plot(t_pixel *origin, t_pixel *dest, t_fdf *fdf)
{
    float   diff_x;
    float   diff_y;
    int     max;
    int     z1;
    int     z2;

    z1 = fdf->map[(int)origin->y][(int)origin->x].z;
    z2 = fdf->map[(int)dest->y][(int)dest->x].z;
    convert_isometric(origin, z1, fdf);
	  convert_isometric(dest, z2, fdf);
    diff_x = dest->x - origin->x;
    diff_y = dest->y - origin->y;
    max = max_calculator(module(diff_x), module(diff_y));
    diff_x /= max;
    diff_y /= max;
    while ((int)(origin->x - dest->x) || (int)(origin->y - dest->y))
    {
        mlx_pixel_put(fdf->mlx, fdf->win, origin->x, origin->y, fdf->map[(int)origin->y][(int)origin->x].color);
        origin->x += diff_x;
        origin->y += diff_y;
    }
}
```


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