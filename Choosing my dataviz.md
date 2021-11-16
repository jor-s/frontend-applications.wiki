# 📊 Choosing my dataviz

My concept consists out of comparing 12 provinces to each other. I noticed during the transformation of my data that some views made it pretty hard to distinguish the capacity difference.

![sketch 1](img/sketch1.jpg)

A stacked bar chart would make it really hard to see the difference between the provinces. The convention used with stacked bar charts is also that you have to make use of percentages. This won't work because I don't want to see relative differences between parking capacities. Some provinces just will have more parking capacities overall. 

A proportional symbol chart could make more sense, because it makes use of absolute numbers and size. However, the user might be overwhelmed by 12 icons. A barchart is be more suitable for my dataviz.

![sketch 2](img/sketch2.jpg)

I also looked into using a pie chart, but I realized that some of my provinces didn't have a lot of parking capacity. They will be barely noticeable compared to the other ones. The same problem here arises just like the stacked bar chart: it makes use of relative difference of the total. I don't want to compare to the total capacity of all the 12 provinces together, but I want to compare the provinces with each other.

![sketch 3](img/sketch3.jpg)

A heatmap looked like a really nice idea, but I found that you can get a more clear idea if you would see bars next to each other. With a heatmap, a view that would show total capacity will put 1 province at the top since it is way higher than the rest. The parking capacity of the other provinces are pretty close to each other.

## Conclusion

In the end, I chose to go for a bar chart because I am then able to easily show the difference between each province next to each other. If there provinces that contain about the same parking capacity, I can make the bar chart interactive by hovering over the bar to see the exact number.
