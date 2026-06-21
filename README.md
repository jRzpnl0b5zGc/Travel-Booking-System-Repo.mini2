<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Travel Booking System</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background:#f4f4f4;
    padding:30px;
}

.container{
    max-width:1000px;
    margin:auto;
    background:#fff;
    padding:25px;
    border-radius:12px;
    box-shadow:0 2px 10px rgba(0,0,0,0.1);
}

h1{
    text-align:center;
    color:#0d6efd;
    margin-bottom:25px;
}

h1 span{
    font-size:35px;
}

.form-group{
    margin-bottom:18px;
}

input, select{
    width:100%;
    padding:14px;
    border:1px solid #ddd;
    border-radius:6px;
    font-size:18px;
}

input:focus,
select:focus{
    outline:none;
    border-color:#0d6efd;
}

.btn{
    width:100%;
    padding:14px;
    border:none;
    border-radius:6px;
    background:#0d6efd;
    color:white;
    font-size:22px;
    cursor:pointer;
    transition:0.3s;
}

.btn:hover{
    background:#0b5ed7;
}

.ticket{
    margin-top:30px;
    background:#eef9f0;
    border:1px solid #cde8d1;
    border-radius:10px;
    padding:20px;
}

.ticket h2{
    color:#198754;
    margin-bottom:20px;
}

.ticket p{
    margin:10px 0;
    font-size:18px;
}

.ticket strong{
    color:#000;
}

.seats{
    margin-top:10px;
    margin-left:25px;
}

.seats li{
    margin:8px 0;
    font-size:18px;
}

.footer-msg{
    margin-top:20px;
    font-size:20px;
}
</style>
</head>

<body>

<div class="container">

    <h1>🚆 Travel Booking System</h1>

    <div class="form-group">
        <input type="text" value="K. Jayanth">
    </div>

    <div class="form-group">
        <input type="text" value="91 9492164896">
    </div>

    <div class="form-group">
        <input type="email" value="jayanthkorukonda753@gmail.com">
    </div>

    <div class="form-group">
        <input type="text" value="Vishakapatnam">
    </div>

    <div class="form-group">
        <input type="text" value="Banaras">
    </div>

    <div class="form-group">
        <input type="text" value="VSKP-BSBS Express">
    </div>

    <div class="form-group">
        <input type="text" value="18523">
    </div>

    <div class="form-group">
        <select>
            <option>09/09/2026</option>
        </select>
    </div>

    <div class="form-group">
        <input type="number" value="2">
    </div>

    <button class="btn">Book Ticket</button>

    <!-- Ticket Confirmation -->

    <div class="ticket">

        <h2>✅ Your Seats are Confirmed!</h2>

        <p><strong>Ticket Number:</strong> TKT624467</p>

        <p><strong>Name:</strong> K. Jayanth</p>

        <p><strong>Phone:</strong> 91 9492164896</p>

        <p><strong>Email:</strong> jayanthkorukonda753@gmail.com</p>

        <p><strong>From:</strong> Vishakapatnam</p>

        <p><strong>Destination:</strong> Banaras</p>

        <p><strong>Train:</strong> VSKP-BSBS Express (18523)</p>

        <p><strong>Date:</strong> 2026-09-09</p>

        <p><strong>Travelers:</strong> 2</p>

        <br>

        <p><strong>Class:</strong> 1st AC</p>
        <p><strong>Coach:</strong> B2</p>

        <ul class="seats">
            <li>B32 - Lower Berth</li>
            <li>B33 - Middle Berth</li>
            <li>B34 - Upper Berth</li>
        </ul>

        <p class="footer-msg">
            Thank you for booking with us. Have a safe journey! ✈️
        </p>

    </div>

</div>

</body>
</html>
