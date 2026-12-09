# Ex08 CAMU Schedule using Bootstrap
## Date:07.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>SLOT</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <h3 align="center"><b>SLOT TIME TABLE - ROSHINII MADHUBALA S 26007010</b></h3>
        <table class="table">
              <tr class="bg-primary">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
              </tr>
              <tr class="bg-danger">
                <td>8-9.30</td>
                <td>PYTHON</td>
                <td>CAD</td>
                <td>FREE SLOT</td>
                <td>PYTHON</td>
                <td>PYTHON</td>
                <td>FREE SLOT</td>
              </tr>
              <tr class="bg-success">
                <td>10-12</td>
                <td>EDM</td>
                <td>FWAD</td>
                <td>FREE SLOT </td>
                <td>EDM</td>
                <td>FWAD</td>
                <td>FREE SLOT</td>
              </tr>       
              <tr class="danger">
                <td>12-1</td>
                <td>LUNCH</td>
                <td>LUNCH</td>
                <td>LUNCH</td>
                <td>LUNCH</td>
                <td>LUNCH</td>
                <td>LUNCH</td>
              </tr>
              <tr class="bg-warning">
                <td>1-3</td>
                <td>FWD</td>
                <td>BEEE</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>

              </tr>
              <tr class="bg-success">
                <td>3-5</td>
                <td>DE</td>
                <td>FREE SLOT</td>
                <td>CA</td>
                <td>DE</td>
                <td>CA</td>
                <td>FREE SLOT</td>   
              </tr>
          </table> 
          <br>
          <table class="table">
               <tr class="bg-primary">
                <th>S.No.</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
                
              </tr>
              <tr class="bg-danger">
                <td>1</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development(FWAD)</td>
                
                
              </tr>
              <tr class="bg-warning">
                <td>2</td>
                <td>19AI301</td>
                <td>Python Programming(PY)</td>
                
                
              </tr>       
              <tr class="bg-success">
                <td>3</td>
                <td>19AI302</td>
                <td>Engineering design and Modelling(EDM)</td>
                
                
              </tr>
              <tr class="bg-danger">
                <td>4</td>
                <td>19CS305</td>
                <td>Computer Architecture</td>
                
                

              </tr>
              <tr class="bg-warning">
                <td>5</td>
                <td>19EE305</td>
                <td>Basic Electrical,Electronics and Measurement Engineering(BEEE)</td>
                
                 
              </tr>
              <tr class="bg-success">
                <td>6</td>
                <td>19EY708</td>
                <td>Career Development Skills(CDS)</td>
              </tr>

          </table>
    </body>
</html>
```



## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
