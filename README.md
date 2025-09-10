# Timetable.index.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2024/2025 School Timetable</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f5f5f5;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            width: 100%;
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }
        
        h1 {
            text-align: center;
            margin-bottom: 20px;
            color: #2c3e50;
        }
        
        .timetable {
            width: 100%;
            border-collapse: collapse;
            table-layout: fixed;
        }
        
        .timetable th, .timetable td {
            border: 1px solid #ddd;
            padding: 10px;
            text-align: center;
            vertical-align: middle;
        }
        
        .timetable th {
            background-color: #3498db;
            color: white;
            font-weight: bold;
        }
        
        .time-header {
            background-color: #2c3e50;
        }
        
        .day-header {
            background-color: #2980b9;
        }
        
        .year-row {
            background-color: #ecf0f1;
        }
        
        .break {
            background-color: #f39c12;
            font-weight: bold;
        }
        
        .lunch {
            background-color: #e74c3c;
            font-weight: bold;
            color: white;
        }
        
        .activities {
            background-color: #9b59b6;
            font-weight: bold;
            color: white;
        }
        
        .subject {
            background-color: #d6eaf8;
        }
        
        .empty {
            background-color: #f9f9f9;
        }
        
        .period {
            font-weight: bold;
            background-color: #eaf2f8;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>2024/2025 School Timetable</h1>
        
        <table class="timetable">
            <thead>
                <tr>
                    <th class="time-header">Time</th>
                    <th class="day-header" scope="col">MON</th>
                    <th class="day-header" scope="col">TUE</th>
                    <th class="day-header" scope="col">WED</th>
                    <th class="day-header" scope="col">THU</th>
                    <th class="day-header" scope="col">FRI</th>
                </tr>
            </thead>
            <tbody>
                <!-- header -->
                <tr>
                    <th class="period" scope="row">8:00 - 8:45</th>
                    <td class="subject" rowspan="2">Mathematics</td>
                    <td class="subject" rowspan="2">English</td>
                    <td class="subject" rowspan="2">Science</td>
                    <td class="subject" rowspan="2">History</td>
                    <td class="subject" rowspan="2">Geography</td>
                </tr>
                
                <!--period 1 -->
                <tr>
                    <th class="period" scope="row">8:45 - 9:30</th>
                </tr>
                
                <!-- Break -->
                <tr>
                    <th class="period" scope="row">9:30 - 9:45</th>
                    <td class="break" colspan="5">BREAK</td>
                </tr>
                
                <!-- Period 2 -->
                <tr>
                    <th class="period" scope="row">9:45 - 10:30</th>
                    <td class="subject">Physical Education</td>
                    <td class="subject">Mathematics</td>
                    <td class="subject">Art</td>
                    <td class="subject">Science</td>
                    <td class="subject">Music</td>
                </tr>
                
                <!-- Period 3 -->
                <tr>
                    <th class="period" scope="row">10:30 - 11:15</th>
                    <td class="subject">English</td>
                    <td class="subject">Science</td>
                    <td class="subject">Mathematics</td>
                    <td class="subject">Physical Education</td>
                    <td class="subject">Drama</td>
                </tr>
                
                <!-- Period 4 -->
                <tr>
                    <th class="period" scope="row">11:15 - 12:00</th>
                    <td class="subject" rowspan="2">History</td>
                    <td class="subject" rowspan="2">Geography</td>
                    <td class="subject">English</td>
                    <td class="subject" rowspan="2">Mathematics</td>
                    <td class="subject" rowspan="2">Science</td>
                </tr>
                
                <!-- Lunch -->
                <tr>
                    <th class="period" scope="row">12:00 - 1:00</th>
                    <td class="lunch" colspan="1">LUNCH</td>
                </tr>
                
                <!-- Period 5 -->
                <tr>
                    <th class="period" scope="row">1:00 - 1:45</th>
                    <td class="subject">Science</td>
                    <td class="subject">ICT</td>
                    <td class="subject">Geography</td>
                    <td class="subject">English</td>
                    <td class="subject">Mathematics</td>
                </tr>
                
                <!-- Period 6 -->
                <tr>
                    <th class="period" scope="row">1:45 - 2:30</th>
                    <td class="subject">Art</td>
                    <td class="subject">Music</td>
                    <td class="subject">Physical Education</td>
                    <td class="subject">Drama</td>
                    <td class="subject">ICT</td>
                </tr>
                
                <!-- Period 7 -->
                <tr>
                    <th class="period" scope="row">2:30 - 3:15</th>
                    <td class="subject">Geography</td>
                    <td class="subject">History</td>
                    <td class="subject">ICT</td>
                    <td class="subject">Art</td>
                    <td class="subject">Physical Education</td>
                </tr>
                
                <!-- Activities -->
                <tr>
                    <th class="period" scope="row">3:15 - 4:00</th>
                    <td class="activities" colspan="5">CLUBS & ACTIVITIES</td>
                </tr>
            </tbody>
        </table>
    </div>
</body>
</html>

