# Power-BI-Assignment-2-DAX-and-Data-Visualization-

Excel & Power BI analytics showcase featuring dynamic charts, automated calculated columns, and essential DAX measures.
The raw datasets are  attached along with this file.

## Dataset Overview

* Amazingcart.xlsx

* Customer_Data.xlsx

* Employee_Layoffs.xlsx

## Data Visualization

These are step-by-step instructions to recreate the visualizations, calculated columns, and DAX measures:

### Question 1

    a)Open Amazingcart.xlsx and highlight the range containing Country and Total Orders.

    b) Navigate to Insert > Charts > Insert Column or Bar Chart.

    c)Select Clustered Column.

    d)Set the chart title to "Countries with Highest Order Placements".

    e)Add Axis Titles: Label the horizontal axis "Country" and the vertical axis "Number of Orders".
    
### Question 2

    a)Open Customer_Data.xlsx and highlight the Date and Order Count columns.

    b)Go to Insert > Charts > Insert Line or Area Chart.

   c)Choose Line with Markers (or standard Line).

   d)Set the chart title to "Count of Orders Received Per Date".

   e)Add Axis Titles: Label the X-axis "Date" and the Y-axis "Order Count".

### Question 3

   a)Open Employee_Layoffs.xlsx and select the Location and Number of Layoffs data columns.

   b)Go to Insert > Charts > Insert Pie or Doughnut Chart.

   c)Select Pie.

   d)Set the chart title to "Locations with Highest Number of Layoffs".

   e)Right-click the pie slices, select Add Data Labels, and position them for clarity.

### Question 4

 a) Select the Calculates columns.
 
 b)Insert a new column titled Calculated Total Price next to Total Price.
 
 DAX:
 
 Calculated Total Price = 'Customer_Data'[Quantity] * 'Customer_Data'[Price]
 
### Question 5

 a)
 

   
