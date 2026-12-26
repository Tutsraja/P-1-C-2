# P-1-C-2
2.1. Dynamically Generated Content with JavaScript (2 hours)
Create a web page that dynamically generates content using JavaScript. The page should include a button that, when clicked, generates a new random number and displays it on the page. Use JavaScript to manipulate the Document Object Model (DOM) to add and remove elements.

Program:-
Index.html:-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Random Number Generator</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Random Number Generator</h1>
    </header>
    <main>
        <button id="generateButton" onclick="generateRandomNumber()">Generate Random Number</button>
        <div id="numberDisplay">
            <!-- Random number will be displayed here -->
        </div>
        <button id="addItemButton" onclick="addItem()">Add Item</button>
        <button id="removeItemButton" onclick="removeItem()"> Remove Last Item</button>
        <ul id="itemList">
            <!-- List items will be added and removed here -->
        </ul>
    </main>
    <footer>
        <p align="center"><a href="https://www.tutsraja.com/"> Tuts Raja</a> &copy;2026 Random Number Generator</p>
    </footer>
    <script src="script.js"></script>
</body>
</html>

script.js:-
// Function to generate and display a random number
function generateRandomNumber() {
    // Generate a random number between 1 and 100
    var randomNumber = Math.floor(Math.random() * 100)+1;

    // Get the numberDisplay div
    var numberDisplay = document.getElementById('numberDisplay');

    // Clear any existing content
    numberDisplay.innerHTML = '';

    // Create a new paragraph element
    var paragraph = document.createElement('p');
    paragraph.innerHTML = 'Random Number: ' + randomNumber;

    // Append the paragraph to the numberDisplay div
    numberDisplay.appendChild(paragraph);
   
}


// Function to add a new item to the list
function addItem() {
    // Get the itemList element
    var itemList = document.getElementById('itemList');

    // Create a new list item element
    var newItem = document.createElement('li');
    newItem.innerHTML = 'Item ' + (itemList.children.length + 1);

    // Append the new item to the itemList
    itemList.appendChild(newItem);
}

// Function to remove the last item from the list
function removeItem() {
    // Get the itemList element
    var itemList = document.getElementById('itemList');

    // Remove the last item if the list is not empty
    if (itemList.children.length > 0) {
        itemList.removeChild(itemList.lastElementChild);
    }
}

Styles.css:-
/* Basic reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Styling for the header */
header {
    background-color: lightcoral;
    color: white;
    padding: 20px;
    text-align: center;
}

/* Styling for the main content */
main {
    padding: 20px;
    text-align: center;
    background-color: #f9f9f9;
}

/* Styling for the button */
button {
    padding: 10px 20px;
    background-color: lightcoral;
    border: none;
    border-radius: 5px;
    color: white;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background-color: darkred;
}

/* Styling for the number display */
#numberDisplay {
    margin-top: 20px;
    font-size: 24px;
    font-weight: bold;
}

/* Styling for the footer */
a, footer {
    text-align: center;
    padding: 10px;
    background-color: #333;
    color: white;
    text-decoration: none;
}




