# HTML-labsheet-5
HTML
# XML AND JAVASCRIPT DOM PRACTICAL (Q1–Q5)

## Q1. Create an XML Document Containing Information About Five Students

**File Name: students.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<students>

    <student>
        <studentID>101</studentID>
        <name>Aryan Tomar</name>
        <course>BCA</course>
        <semester>1</semester>
        <email>aryan@gmail.com</email>
        <marks>85</marks>
    </student>

    <student>
        <studentID>102</studentID>
        <name>Rahul Sharma</name>
        <course>BBA</course>
        <semester>2</semester>
        <email>rahul@gmail.com</email>
        <marks>80</marks>
    </student>

    <student>
        <studentID>103</studentID>
        <name>Aman Kumar</name>
        <course>B.Com</course>
        <semester>1</semester>
        <email>aman@gmail.com</email>
        <marks>78</marks>
    </student>

    <student>
        <studentID>104</studentID>
        <name>Rohit Singh</name>
        <course>BA</course>
        <semester>3</semester>
        <email>rohit@gmail.com</email>
        <marks>90</marks>
    </student>

    <student>
        <studentID>105</studentID>
        <name>Vikas Verma</name>
        <course>BCA</course>
        <semester>2</semester>
        <email>vikas@gmail.com</email>
        <marks>88</marks>
    </student>

</students>
```

## Q2. Create an XML Document Containing Details of Five Books

**File Name: books.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<books>

    <book>
        <bookID>B101</bookID>
        <title>Learn HTML</title>
        <author>John Smith</author>
        <publisher>ABC Publications</publisher>
        <price>350</price>
        <category>Programming</category>
    </book>

    <book>
        <bookID>B102</bookID>
        <title>Learn CSS</title>
        <author>David Miller</author>
        <publisher>XYZ Publications</publisher>
        <price>400</price>
        <category>Web Designing</category>
    </book>

    <book>
        <bookID>B103</bookID>
        <title>JavaScript Basics</title>
        <author>Robert Brown</author>
        <publisher>ABC Publications</publisher>
        <price>450</price>
        <category>Programming</category>
    </book>

    <book>
        <bookID>B104</bookID>
        <title>Python Programming</title>
        <author>James Wilson</author>
        <publisher>Tech Publications</publisher>
        <price>500</price>
        <category>Programming</category>
    </book>

    <book>
        <bookID>B105</bookID>
        <title>XML Guide</title>
        <author>Michael Lee</author>
        <publisher>XYZ Publications</publisher>
        <price>300</price>
        <category>Web Technology</category>
    </book>

</books>
```

## Q3. HTML Webpage Using JavaScript DOM Methods

**File Name: q3.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Student List</title>
</head>
<body>

    <h1 id="heading">Student Information</h1>

    <h2>Student Names</h2>

    <ul>
        <li class="student">Aryan Tomar</li>
        <li class="student">Rahul Sharma</li>
        <li class="student">Aman Kumar</li>
        <li class="student">Rohit Singh</li>
        <li class="student">Vikas Verma</li>
    </ul>

    <p id="result"></p>

    <button onclick="showData()">Display Information</button>

    <script>
        function showData() {

            // Using getElementById()
            var heading = document.getElementById("heading");

            // Using getElementsByTagName()
            var students = document.getElementsByTagName("li");

            // Using querySelector()
            var firstStudent = document.querySelector(".student");

            var output = "Total Students: " + students.length + "<br>";

            output += "First Student: " + firstStudent.innerHTML + "<br>";

            output += "Student List:<br>";

            for (var i = 0; i < students.length; i++) {
                output += students[i].innerHTML + "<br>";
            }

            heading.innerHTML = "Student Details";
            document.getElementById("result").innerHTML = output;
        }
    </script>

</body>
</html>
```

## Q4. Change Heading, Paragraph and Background Color Using JavaScript DOM

**File Name: q4.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript DOM Example</title>
</head>
<body>

    <h1 id="heading">Welcome to My Webpage</h1>

    <p id="para">
        This is the original paragraph of the webpage.
    </p>

    <button onclick="changeContent()">Click Here</button>

    <script>
        function changeContent() {

            // Change Heading
            document.getElementById("heading").innerHTML =
            "Welcome to JavaScript DOM";

            // Change Paragraph
            document.getElementById("para").innerHTML =
            "The heading, paragraph and background color have been changed successfully.";

            // Change Background Color
            document.body.style.backgroundColor = "lightblue";
        }
    </script>

</body>
</html>
```

## Q5. Read and Display Student Information From XML Using JavaScript DOM

### File 1: students.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<students>

    <student>
        <id>101</id>
        <name>Aryan Tomar</name>
        <course>BCA</course>
        <semester>1</semester>
        <marks>85</marks>
    </student>

    <student>
        <id>102</id>
        <name>Rahul Sharma</name>
        <course>BBA</course>
        <semester>2</semester>
        <marks>80</marks>
    </student>

    <student>
        <id>103</id>
        <name>Aman Kumar</name>
        <course>B.Com</course>
        <semester>1</semester>
        <marks>78</marks>
    </student>

    <student>
        <id>104</id>
        <name>Rohit Singh</name>
        <course>BA</course>
        <semester>3</semester>
        <marks>90</marks>
    </student>

    <student>
        <id>105</id>
        <name>Vikas Verma</name>
        <course>BCA</course>
        <semester>2</semester>
        <marks>88</marks>
    </student>

</students>
```

### File 2: index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Display Student XML Data</title>
</head>
<body>

    <h1>Student Information From XML</h1>

    <button onclick="loadStudents()">Load Student Data</button>

    <br><br>

    <table border="1" cellpadding="10">
        <tr>
            <th>Student ID</th>
            <th>Name</th>
            <th>Course</th>
            <th>Semester</th>
            <th>Marks</th>
        </tr>

        <tbody id="studentData"></tbody>
    </table>

    <script>
        function loadStudents() {

            var xhr = new XMLHttpRequest();

            xhr.open("GET", "students.xml", true);

            xhr.onload = function() {

                if (xhr.status === 200 || xhr.status === 0) {

                    var xml = xhr.responseXML;

                    var students = xml.getElementsByTagName("student");

                    var output = "";

                    for (var i = 0; i < students.length; i++) {

                        var id = students[i].getElementsByTagName("id")[0].textContent;

                        var name = students[i].getElementsByTagName("name")[0].textContent;

                        var course = students[i].getElementsByTagName("course")[0].textContent;

                        var semester = students[i].getElementsByTagName("semester")[0].textContent;

                        var marks = students[i].getElementsByTagName("marks")[0].textContent;

                        output += "<tr>";
                        output += "<td>" + id + "</td>";
                        output += "<td>" + name + "</td>";
                        output += "<td>" + course + "</td>";
                        output += "<td>" + semester + "</td>";
                        output += "<td>" + marks + "</td>";
                        output += "</tr>";
                    }

                    document.getElementById("studentData").innerHTML = output;

                } else {
                    alert("Unable to load XML file");
                }
            };

            xhr.onerror = function() {
                alert("Error loading XML file");
            };

            xhr.send();
        }
    </script>

</body>
</html>
```

