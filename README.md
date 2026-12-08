# EX01 Developing a Simple Webserver
## Date:

## AIM:
To develop a simple webserver to serve html pages and display the list of protocols in TCP/IP Protocol Suite.

## PROCEDURE:

Step 1: Open Notepad on the computer by clicking the Start menu and searching for Notepad.

Step 2: Create a new file in Notepad to write the HTML program.

Step 3: Type the HTML code required to create a webpage for displaying the TCP/IP Protocol Suite.

Step 4: Add the webpage title as "TCP/IP Protocol Suite" using the HTML title tag.

Step 5: Use HTML heading tags to display the main heading and the names of the four layers.

Step 6: Add the protocols under each layer:
- Application Layer – HTTP, HTTPS, FTP, SMTP, DNS, DHCP.
- Transport Layer – TCP, UDP.
- Internet Layer – IP, ICMP.
- Network Access Layer – Ethernet, Wi-Fi, PPP.
Step 7: Apply CSS styles to the webpage by adding background colours, borders, headings and paragraph formatting.

Step 8: Save the HTML file by clicking File → Save As.

Step 9: Enter the filename as index.html and select All Files in the Save as type option.

Step 10: Open Command Prompt in the folder where the HTML file is saved.

Step 11: Start the web server by entering the command python -m http.server 8000.

Step 12: Open a web browser and enter http://localhost:8000 in the address bar.

Step 13: The created webpage will appear in the browser, displaying all four layers and their corresponding protocols.

Step 14: Check the webpage to ensure that the contents are displayed properly.

## PROGRAM:


<!DOCTYPE html>
<html>
<head>
    <title>TCP/IP Protocol Suite</title>

    <style>
        body {
            background-color: #eef5f9;
            font-family: Arial, sans-serif;
            margin: 30px;
            text-align: center;
        }

        h1 {
            color: #174873;
        }

        p {
            color: #333333;
            font-size: 17px;
        }

        .layer {
            background-color: white;
            border: 2px solid #397ca5;
            border-radius: 10px;
            margin: 18px auto;
            padding: 15px;
            width: 75%;
        }

        h2 {
            color: #176b87;
        }

        .protocol {
            color: #444444;
            font-size: 16px;
            word-spacing: 12px;
        }

        footer {
            margin-top: 30px;
            color: #555555;
        }
    </style>
</head>

<body>

    <h1>TCP/IP PROTOCOL SUITE</h1>

    <p>
        The TCP/IP Protocol Suite is a collection of
        communication protocols used to connect devices
        and transfer information over networks.
    </p>

    <div class="layer">
        <h2>1. Application Layer</h2>
        <p class="protocol">
            HTTP | HTTPS | FTP | SMTP | DNS | DHCP
        </p>
        <p>
            Provides network services for applications
            and users.
        </p>
    </div>

    <div class="layer">
        <h2>2. Transport Layer</h2>
        <p class="protocol">
            TCP | UDP
        </p>
        <p>
            Provides communication between devices
            and manages data delivery.
        </p>
    </div>

    <div class="layer">
        <h2>3. Internet Layer</h2>
        <p class="protocol">
            IP | ICMP
        </p>
        <p>
            Handles addressing and routing of data
            packets across networks.
        </p>
    </div>

    <div class="layer">
        <h2>4. Network Access Layer</h2>
        <p class="protocol">
            Ethernet | Wi-Fi | PPP
        </p>
        <p>
            Handles the transmission of data through
            the physical network.
        </p>
    </div>

    <footer>
        <p>TCP/IP Protocol Suite - Computer Networks Practical</p>
    </footer>

</body>
</html>


## OUTPUT:
![image alt](https://github.com/kamaliniaccess08/KAMALINI-EX1/blob/a2add100e72a567952ea41d696a56d7d6756daca/Screenshot%202026-12-08%20211021.png)

## RESULT:
Thus, a simple web server was developed using HTML in Notepad, and the list of protocols in the TCP/IP Protocol Suite was successfully displayed in a web browser.

