# ColorAI Documentation

<p style="text-align: justify;">ColorAi is a type of <span style="font-weight: bold;">simple</span> supervised classification machine learning AI. It can classify what shade of color the given rgb is and can also learn new color base on what the teacher teach it. The performance of this AI will depend on what you teach it. It uses <span style="font-weight: bold;">KNN (K-nearest neighbor) and Random Forest algorithm's </span> to calculate inputs</p>


###### dependencies
1. python3
1. pandas
1. numpy
1. sklearn
1. matplotlib


<br><br><br>


### Class

##### ColorAI(n_neighbors):
    parameters:
> `n_neigbors `: default value 15
br

> set number of neigbors for KNN algorithm



<br><br><br>


### Methods

###### showMethods()
    parameter:
> Accept no parameter
<br>

> Print all availble methods 

<br><br>
###### showDataMemory()
    parameter:
> Accept no parameter
<br>

> Print out all the data in datasets

<br><br>
###### accuracyTest()
    parameter:
> Accept no parameter
<br>

> Print out the accuracy of the data set being use

<br><br>
###### getColor(color_inp, data_ref, ret_val, show_predicted)
    parameter:
> `color_inp `= list of 3 intiger.
<br>

> `data_ref `= A read csv file
<br>

> `ret_val` = bool, if True it will return a value of a color name. default value False
<br>

> `show_predicted `= bool, if True will print a value of a color name. default value True

<br><br>
##### teach(save_count)
This method will ask for a rgb value of color and will try to predict that color. 
<br>
    parameter
> `save_count `= int, number of times the new data will added to the data sets, default value 1

<br><br>
###### getColorFromImage(show_plot, show_info, read_img):
    parameter
> `show_plot `= bool, if True will plot the image, default value False
<br>

> `show_info `= bool, if True will print all the information about the image, default value False
<br>

> `read_img `= string either ("strips", "full"), "strips" value will proccess the image by slicing it on top bottom and middle to find a prominent color on image, "full" value will process the whole image (This method takes longer to process)