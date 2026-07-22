coffee-shops
================

List of coffee shops to go to!

``` r
print(df)
```

    ## # A tibble: 19 × 6
    ##    name               address             city  zip_code ava_rating misha_rating
    ##    <chr>              <chr>               <chr>    <dbl>      <dbl> <lgl>       
    ##  1 Crema              ""                  Minn…       NA         NA NA          
    ##  2 Smith              ""                  Eden…       NA         NA NA          
    ##  3 The lobby          ""                  Exce…       NA         NA NA          
    ##  4 Jones Coffee       ""                  Chas…       NA         NA NA          
    ##  5 Spyhouse           ""                  St P…       NA          3 NA          
    ##  6 Silver Fern        ""                  Minn…       NA          4 NA          
    ##  7 Fina's             ""                  Wayz…       NA          5 NA          
    ##  8 Getaway Motor Cafe ""                  Carv…       NA         NA NA          
    ##  9 In the loop        ""                  Minn…       NA         NA NA          
    ## 10 Grocer's table     ""                  Wayz…       NA          4 NA          
    ## 11 Brim               ""                  Edina       NA         NA NA          
    ## 12 Momo Cafe          ""                  Minn…       NA          4 NA          
    ## 13 Jenni's Cafe       ""                  St P…       NA         NA NA          
    ## 14 Cafe Milagro       ""                  St P…       NA         NA NA          
    ## 15 Fawkes Alley       ""                  Minn…       NA         NA NA          
    ## 16 Tact Coffee        ""                  St P…       NA         NA NA          
    ## 17 Cafe Yoto          ""                  Minn…       NA         NA NA          
    ## 18 Boba 4EVA          ""                  Stil…       NA         NA NA          
    ## 19 Little Joy Coffee  "300 Division St S" Nort…    55057         NA NA

Where are they?

``` r
ggplot(df, aes(x = city)) +
  geom_histogram(fill = "pink", stat = "count") +
  labs(title = "Coffee shops by city", x = "Cities", y = "Count")
```

    ## Warning in geom_histogram(fill = "pink", stat = "count"): Ignoring unknown
    ## parameters: `binwidth` and `bins`

![](coffee-shops_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->
