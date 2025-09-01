<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Happy Onam Poster</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@400;700&display=swap');

    body {
      margin: 0;
      background: linear-gradient(135deg, #fefcea, #f1da36, #e0a800);
      font-family: 'Poppins', sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      color: #4b2e00;
      text-align: center;
      padding: 20px;
    }

    .poster {
      background: white;
      border-radius: 20px;
      padding: 40px 30px 60px 30px;
      max-width: 600px;
      box-shadow: 0 8px 30px rgba(0,0,0,0.15);
      position: relative;
      overflow: hidden;
    }

    .poster::before, .poster::after {
      content: '';
      position: absolute;
      width: 200px;
      height: 200px;
      background: radial-gradient(circle, #ff6f00 40%, transparent 70%);
      border-radius: 50%;
      top: -80px;
      right: -80px;
      opacity: 0.15;
      transform: rotate(45deg);
    }

    .poster::after {
      top: auto;
      bottom: -80px;
      left: -80px;
      right: auto;
      background: radial-gradient(circle, #43a047 40%, transparent 70%);
    }

    h1 {
      font-family: 'Great Vibes', cursive;
      font-size: 3.8rem;
      margin-bottom: 15px;
      color: #d84315;
      text-shadow: 2px 2px 3px #f9d976;
    }

    h2 {
      font-weight: 700;
      font-size: 1.8rem;
      margin-bottom: 25px;
      color: #6d4c41;
    }

    .images {
      display

