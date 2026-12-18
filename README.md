# Ex.03 Book Front Cover Page Design
## Date:
18-12-2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Ocean Book Cover</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            min-height: 100vh;
            display: grid;
            place-items: center;
            background: radial-gradient(circle at top, #cfd8dc, #90a4ae);
            font-family: "Trebuchet MS", sans-serif;
        }

        .book {
            position: relative;
            width: 330px;
            height: 470px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            align-items: center;
            padding: 34px 20px 28px;
            color: #fff;
            background: linear-gradient(180deg, #0d2b45 0%, #14507a 55%, #1f8a9e 100%);
            border-radius: 4px 14px 14px 4px;
            box-shadow: -10px 12px 25px rgba(0,0,0,0.45);
            overflow: hidden;
        }

        .book::before {
            content: "";
            position: absolute;
            left: 0; top: 0; bottom: 0;
            width: 16px;
            background: linear-gradient(90deg, #06182a, #0d2b45);
            border-right: 2px solid #f4c95d;
        }

        .tag {
            font-size: 11px;
            letter-spacing: 5px;
            color: #f4c95d;
            text-transform: uppercase;
        }

        .title {
            text-align: center;
            line-height: 1.05;
        }

        .title span {
            display: block;
            font-size: 15px;
            letter-spacing: 6px;
            color: #b2ebf2;
        }

        .title strong {
            display: block;
            font-size: 44px;
            letter-spacing: 3px;
            font-weight: 800;
            color: #ffffff;
            text-shadow: 3px 3px 0 #f4c95d;
        }

        .art {
            width: 230px;
            height: 150px;
            border-radius: 50% 50% 12px 12px;
            border: 3px solid #f4c95d;
            background: linear-gradient(#ffd89b, #ff9a76);
            overflow: hidden;
        }

        .art svg { width: 100%; height: 100%; display: block; }

        .sub {
            font-style: italic;
            font-size: 14px;
            color: #e0f7fa;
        }

        .author {
            padding: 6px 22px;
            border-top: 2px solid #f4c95d;
            border-bottom: 2px solid #f4c95d;
            font-size: 15px;
            letter-spacing: 4px;
            color: #f4c95d;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <div class="book">
        <div class="tag">A Sea Adventure</div>

        <div class="title">
            <span>BEYOND THE</span>
            <strong>BLUE</strong>
            <strong>HORIZON</strong>
        </div>

        <div class="art">
            <svg viewBox="0 0 230 150" xmlns="http://www.w3.org/2000/svg">
                <circle cx="115" cy="78" r="32" fill="#fff3b0"/>
                <rect x="0" y="82" width="230" height="70" fill="#1565a0"/>
                <path d="M0 100 Q 29 90 58 100 T 115 100 T 172 100 T 230 100 V150 H0Z" fill="#0d47a1"/>
                <path d="M0 118 Q 29 108 58 118 T 115 118 T 172 118 T 230 118 V150 H0Z" fill="#0b3a82"/>
                <path d="M100 86 L100 50 L135 86Z" fill="#ffffff"/>
                <path d="M96 86 H140 L132 96 H104Z" fill="#6d4c41"/>
            </svg>
        </div>

        <div class="sub">Every voyage begins with a single wave</div>

        <div class="author">THILACK</div>
    </div>

</body>
</html>
```


## OUTPUT:
<img width="1280" height="728" alt="thilack_cover_chrome_http" src="https://github.com/user-attachments/assets/a18360fc-95d5-4c97-9f6d-c602b4b9e3d0" />



## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
