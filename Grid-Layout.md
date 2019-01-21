In this part of the lab, you'll learn how to use the Bootstrap grid system to layout content.

## Using the grid system for layout

Bootstrap uses a [grid system](https://getbootstrap.com/docs/4.1/layout/grid/)for layout. This will let you organize your content into rows and columns. For example, on the home page, you can use the following to center an image in a single column:

```
  <div class="container">
    <div class="row">
      <div class="col-lg">
        <img src="/images/horses.jpg">
      </div>
    </div>
  </div>
```

You will want to add a style to ensure the image fits in the container:

```
img {
  width: 100%;
}
```

Play with some of the styles on the Bootstrap site to try out different numbers of columns.