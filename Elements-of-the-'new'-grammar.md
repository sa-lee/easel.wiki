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

For example, a brushed scatter plot, that highlights:

```
# define a scatter
p <- pin(mtcars) %>% visualise(x = mpg, y = wt) %>% draw_points()
# a brush is initialized with respect to the data
# this is so we know how to go from px space to data space
# in this case we project the emitted data onto mtcars as a rectangle
# this results in a 'reactive' plot tibble from the result of brushing
# where the callback function has defined a new data set with xmin, xmax, ymin, ymax columns
brush <- p %>% control_drag(callback = project_px_to_rect) %>% draw_rect()
# to make the brush highlight we can mutate p by the brush
p %>% mutate_opt(opt_colour = if_else(inside(aes_x, aes_y, brush), "red", "black"))  
```

# Technical details
