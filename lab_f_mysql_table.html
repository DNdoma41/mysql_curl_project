<?php
// Part 1: Retrieve data from the API and decode it

$curl = curl_init();

curl_setopt_array($curl, [
    CURLOPT_URL => "https://dummyjson.com/products",
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_ENCODING => "",
    CURLOPT_MAXREDIRS => 10,
    CURLOPT_TIMEOUT => 30,
    CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
    CURLOPT_CUSTOMREQUEST => "GET",
    CURLOPT_HTTPHEADER => [],
]);

$response = curl_exec($curl);
$err = curl_error($curl);

curl_close($curl);

if ($err) {
    echo "cURL Error #:" . $err;
} else {
    // Decode the JSON response into an associative array
    $myArray = json_decode($response, true);

    // Check if decoding was successful
    if ($myArray === null) {
        die('Error decoding JSON');
    }

    // Access the 'products' array within the decoded array
    $products = $myArray['products'];

    // Database connection details
    $servername = "uborujaniii.info";
    $username = "David1";
    $password = "Selfish2020@";
    $dbname = "LABASSIGNF";

    // Create a connection
    $conn = new mysqli($servername, $username, $password, $dbname);

    // Check the connection
    if ($conn->connect_error) {
        die("Connection failed: " . $conn->connect_error);
    }

    // Loop through each product in the array and insert into the 'products' table
    foreach ($products as $product) {
        $id = $product['id'];
        $title = $conn->real_escape_string($product['title']); // Corrected key to match the JSON response and added escaping
        $description = $conn->real_escape_string($product['description']); // Added escaping
        $price = $product['price'];
        $discountPercentage = $product['discountPercentage'];
        $rating = $product['rating'];
        $stock = $product['stock'];
        $brand = $conn->real_escape_string($product['brand']); // Added escaping
        $category = $conn->real_escape_string($product['category']); // Added escaping

        // SQL statement to insert data
        $sql = "INSERT INTO products (ID, TITLE, DESCRIPTION, PRICE, DISCOUNTPPERCENTAGE, RATING, STOCK, BRAND, CATEGORY)
                VALUES ('$id', '$title', '$description', '$price', '$discountPercentage', '$rating', '$stock', '$brand', '$category')";

        // Execute the SQL statement
        if ($conn->query($sql) === TRUE) {
            echo "Record inserted successfully for product ID: $id\n";
        } else {
            echo "Error inserting record for product ID: $id - " . $conn->error . "\n";
        }
    }

    // Close the connection
    $conn->close();
}

?>

