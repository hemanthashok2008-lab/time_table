# Ex04 Time Table
# Date:08-12-2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
    <html>
        <head>
            <title>schedule</title>
            <style>
                table,tr,th,td{
                    border:7px solid blueviolet;
                    border-collapse: collapse;
                    text-align: center;

            }
            table{
                margin-left:auto;
                margin-right: auto;
                height:100px;
                width:50%;
                padding: 5px;
                
                

            }
            img{
                display:block;
                margin-left: auto;
                margin-right: auto;
                margin-bottom: 20px;

            }
            th{
                background-color: aqua;
            }
            td{
                background-color: bisque;
            }
            .lk{
                background-color:gainsboro;
            }
            
            
            
        </style>
        <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-17 113923.png">
    </head>
    <body>
        <table>
            <caption><h3>TIMETABLE</h3></caption>
            <tr>
                <th>DAY</th>
                <th>8:00am to 9:30am</th>
                <th>9:45am to 11:15am</th>
                <th>11:15am to 12:15pm</th>
                <th>12:15pm to 1:00pm</th>
                <th>1:15pm to 2:45pm</th>
                <th>3:00pm to 4:30pm</th>
            </tr>
            <tr>
                <th>MON</th>
                <td rowspan="2">WEB DEVOLOPMENT</td>
                <td>DIGITAL ELECTRONICS</td>
                <td rowspan="6"><span>LUNCH</span></td>
                <td rowspan="6">MENTOR MEET</td>
                <td>    -</td>
                <td>    -</td>
            </tr>
            <tr>
                <th>TUESDAY</th>
                
                <td>PYTHON</td>
                
                
                <td>ENGINEERING MECHANICS</td>
                <td>    -</td>
            </tr>
            <tr>
                <th>WEDNESDAY</th>
                <td>MATHS(STATISTICS)</td>
                <td>    -</td>
                
                
                <td>    -</td>
                <td>ENGINEERING MECHANICS</td>
            </tr>
            <tr>
                <th>THURSDAY</th>
                <td>DIGITAL ELECTRONICS</td>
                <td>PYTHON</td>
                
                
                <td>EDM</td>
                <td>    -</td>
            </tr>
            <tr>
                <th>FRIDAY</th>
                <td>EDM</td>
                <td>    -</td>
                
                
                <td>    -</td>
                <td>    -</td>
            </tr>
            <tr>
                <th>SATURDAY</th>
                <td>MATHS(STATISTICS)</td>
                <td>PYTHON</td>
                
                
                <td>WEB DEVELOPMENT</td>
                <td>    -</td>
            </tr>

        </table><br>
    
        <table>
            <tr>
                
                <th class="lk">S.NO </th>
                <th class="lk">SUBJECT CODE</th>
                <th class="lk">SUBJECT NAME</th>

            </tr>
            <tr>
                <td class="lk">1</td>
                <td class="lk">19AI414</td>
                <td class="lk">FUNDAMENTALS OF WEB APPLICATION</td>
            </tr>
            <tr>
                <td class="lk">2</td>
                <td class="lk">19AI303</td>
                <td class="lk">ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
            </tr>
            <tr>
                <td class="lk">3</td>
                <td class="lk">19AI302</td>
                <td class="lk">ENGINEERING DESIGN AND MODELLING</td>
            </tr>
            <tr>
                <td class="lk">4</td>
                <td class="lk">19AI301</td>
                <td class="lk">PYTHON PROGRAMMING</td>
            </tr>
            <tr>
                <td class="lk">5</td>
                <td class="lk">SH2211</td>
                <td class="lk">STATISTICS AND NUMERICAL METHODS</td>
            </tr>
            <tr>
                <td class="lk">6</td>
                <td class="lk">19EE404</td>
                <td class="lk">DIGITAL ELECTRONICS</td>
            </tr>
        

        </table>
    </body>
    </html>
# OUTPUT
<img width="1917" height="1072" alt="Screenshot 2026-12-08 124613" src="https://github.com/user-attachments/assets/a9fc2183-7e1a-4c18-9d78-10682a2009ad" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
