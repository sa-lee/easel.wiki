This is a brief update on the status of `easel` our new graphics package.

## Data structure(s)

The central data structure of `easel` is a modified tibble called a plot tibble (`tbl_pl`)
a plot tibble represents a single layer to be drawn on a graphic, as well as a set of instructions
for how to draw the graphic. It does this by name mangling columns so they directly represent 
aesthetics (`aes_`) or options for a given geometry (`opt_`) and a column representing the geometry
to be drawn `geom`. Multiple layers are expressed as a `tbl_pl_list` which is just a list of plot tibbles.

A set of instructions for how to produce a plot tibble (and hence render the graphic) is contained  
in an attribute we call pipeline, which is a list of function calls. The evaluation of the pipeline is deferred until the plot is rendered.

These can be made mutable (or turned into a mutibble, ha) via a call to the pin function which places a tibble into an environment.


# Static Grammar Elements
## Visualise (the mapping from variables to aesthetics)

This is the function that performs the `aes_` name mangling, think of it like ggplot's aes except the results are visible to the user.

```
mtcars %>% visualise(x = wt, y = mpg) 
# adds aes_x and aes_y columns
```

## Draw, mutate, mesh (adding in marks)

This function triggers a new layer to be drawn (maybe layer is a better verb?) and will initialise a tbl_pl_list. It will add in a new column called `geom` corresponding to the mark to be drawn, and any options passed to the function call will be name mangled as a new column(s) called `opt_`, this lets us differentiate between aesthetics and options to a plot. 

A static scatter plot
```
mtcars %>% visualise(x = wt, y = mpg) %>% draw_points(colour = "red")
# now there is a geom column and a opt_colour column
```

Multiple layers can be specified by trigger new calls to draw
```
mtcars %>% 
    visualise(x = wt, y = mpg) %>% 
    draw_points() %>%
    draw_lines()
# now a tbl_pl_list where the second element contains geom = "line"
```

Aesthetics can modified in the pipeline via a call to `mutate_aes` although maybe plain old `visualise` is best here.

```
mtcars %>% 
    visualise(x = wt, y = mpg) %>% 
    draw_points() %>%
    mutate_aes(colour = cyl) %>%
    draw_lines()
```

For adding independent data layers, we could introduce a newdata argument to the `draw_` functions except that seems like the inheritance of aes terms could get tricky. Instead we propose the use of `mesh` for combining data independent layers

```
regression_df <- broom::augment(lm(mpg ~ wt, data = mtcars))
mtcars %>% 
    visualise(x = wt, y = mpg) %>% 
    draw_points() %>%
    mesh(., 
         regression_df %>% 
                visualise(x = wt, y = .fitted) %>%
                draw_lines()
    )
```

## Group by

This is roughly equivalent to dplyr::group_by except it triggers aesthetics being grouped before a visualise.

```
mtcars %>% group_by(cyl) %>% visualise(x = wt, y = mpg) %>% draw_lines()
#  three lines for each cylinder
```

## Summarise (statistical transformations)

Here we can precompute any statistical transformations and make them independent of drawing the graphic.
For example a raw specification of a histogram:

```{r}
mtcars %>% visualise(x = wt) %>% summarise_bins() %>% draw_rects()
```
All of these functions use `dplyr` in the backend, so could in theory be pushed back to a database.

# Interactive grammar elements

## Pin and Put

As mentioned above pin makes a data.frame mutable (a mutibble) by placing it inside of an environment, so when any of the above functions are called they act only on the data frame enclosed inside the environment (the data frame itself does not change). Put lets you write directly to the data frame inside the environment and those changes persist. I'm still not completely sold on mutability as a requirement but it does seem make sense when it comes event handling. 

## Control

The control verb specifies an event, like a click, to be observed on the plot tibble and how the callback to the plot tibble is defined. These functions take the plot tibble as input and a function which has two arguments a .data argument and .emitted. 

An alternative would be define these functions by noting that they should only return the emitted (reactive) data, with a handler that projects the emitted data from pixel space back into data space.
More thoughts on this see issue #2

### What's in a brush?
Let's consider what's needed to construct a simple rectangular brush on top of a scatter plot:
1. We need to define the static component of the plot
2. We need to define a rectangular data model that is updated upon a drag event 
3. We need to draw a rectangle based on 2.

What would that look like in our API?

```
# define a scatter
p <- pin(mtcars) %>% visualise(x = mpg, y = wt) %>% draw_points()
# a brush is initialized with respect to the data
# this is so we know how to go from px space to data space
# in this case we project the emitted data onto mtcars as a rectangle
# this results in a 'reactive' plot tibble from the result of brushing
# where the callback function has defined a new data set with xmin, xmax, ymin, ymax columns
brush <- p %>% control_drag(callback = project_px_to_rect) %>% draw_rect()
```

Now what if we want to modify the graphic based on the brush, for example colour brushed points
red. Our pipeline above carries all the information necessary to render the brush, we just need an additional 
step
3. If the points x,y are in the brush colour them red, else leave them black

In our API we could achieve this by mutating the opt_colour column 
```
# to make the brush highlight we can mutate p by the brush
p %>% mutate(opt_colour = if_else(inside(aes_x, aes_y, brush), "red", "black"))  
```

The flexibility of the callback function here enables optimizations, for example the control_drag could modify the colour option by writing directly to the data using put inside the callback. 

Stringing multiple control elements together enables the user to differentiate between events that modify the brush or modify the device, for example, to allow a drag then mousewheel (making a brush zoom in and out), we could simply add another event:

```
p %>% control_drag() %>% control_wheel() %>% draw_rect()
```

While to enable pan and zoom, we would need to modify the scales of the plot.

# Technical details

All the magic of this approach lies on how the plot is eventually compiled and rendered. At the moment static plots are drawn with ggplot2, where each layer's pipeline is evaluated and generates a call to ggplot. Interactive graphics are trickier: the current approach is to render each layer statically, then to bring in interactivity via shiny. This introduces a bottleneck in terms of updating a brush, since the rectangle is drawn with grid, which is prohibitively slow. It also means custom events need to be defined via custom JS as shiny does not provide the low level of control we are interested in...for example we have defined a low-level drag event which composes mousedown-mousemove-mouseup to send back to R (via shiny). 

So I am stuck with two technical details (see also issue [#2](https://github.com/sa-lee/easel/issues/2)):

- drawing things that are the result of an interactive event and differentiating between when to draw with ggplot2 vs when to draw on a canvas with JS.  
- consistently implementing interactivity (kinda shoddy at the moment), on top of a static PNG, and projecting correctly from pixel space to data space
- my somewhat beginner JS skills
- the right design choice (should we go straight to JS for both drawing and interactivity or get R to do the drawing and handle interactivity with JS, this question would be a lot more straightforward if there was a working canvas graphics device in R). I feel like the former option is the one we'd have to go with eventually, so maybe its a good idea just to start there?

Elaborating on that last point, perhaps we could just use a 'light' vega-lite to draw the graphics. Semantically, there's not much different between our specifications and a vegalite spec json file, perhaps the magic render function for interactive graphics could compile down to a vegalite spec. The graphic would still need to be rendered with shiny so R has easy access to the client side data, and we could implement callbacks with javascript as additions to the vegalite spec.     

