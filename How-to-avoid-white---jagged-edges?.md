## ISSUE ##

When painting with locking mask enabled, edges have white areas or jaggies:<br>
![white edges](https://cloud.githubusercontent.com/assets/5438317/12450592/b294d81a-bfbf-11e5-9d27-45fdb3c0d724.jpg)


## POSSIBLE SOLUTIONS ##

### USE THRESHOLD ###
Enable: [x] Use Threshold and set Paint Threshold higher to 250-254<br>
Results:<br>
![](https://cloud.githubusercontent.com/assets/5438317/12450705/4036af7c-bfc0-11e5-99ee-a3a609e95397.jpg)

### USE POINT FILTERING ###
Use Filter Mode: Point, instead of Bilinear<br>
Before:<br>
![](https://cloud.githubusercontent.com/assets/5438317/12451081/48dabbbc-bfc2-11e5-84a6-7faf05759b9d.jpg)
<br>
After:<br>
![](https://cloud.githubusercontent.com/assets/5438317/12451104/6bf7a466-bfc2-11e5-97c5-2ed0351af6a2.jpg)
