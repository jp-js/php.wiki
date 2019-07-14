<!DOCTYPE html>
<html>
    <head>
        <title> form validation </title>
    </head>
    <body>
        <style type="text/css">
        
        .error {
        color: red;
        }
        </style>
        <?php
        // define variables and set empty values //
        $name  = $email = $gender = $comment =  $website = "";
        $nameErr = $emailErr = $genderErr =$commentErr=  $websiteErr = "";
        if($_SERVER["REQUEST_METHOD"]=="POST"){
        // name filled validation  //
        if(empty($_POST["name"]))
        {
        $nameErr = "*Name is empty";
        }
        else
        {
        $name = test_input($_POST["name"]);
        if (!preg_match("/^[a-zA-Z]*$/", $name))
        {
        $nameErr = "Only letter and whitespace";
        }
        }
        
        // Email filled validation //
        if(empty($_POST["email"]))
        {
        $emailErr = "*Email is empty";
        }
        else
        {
        $email = test_input($_POST["email"]);
        if (!filter_var($email, FILTER_VALIDATE_EMAIL))
        {
        $emailErr = "Invalid email format";
        }
        }
        
        // website filled validation //
        if(empty($_POST["website"]))
        {
        $websiteErr = "";
        }
        else
        {
        $website = test_input($_POST["website"]);
        if (!preg_match("/\b(?:(?:https?|ftp):\/\/|www\.)[-a-z0-9+&@#\/%?=~_|!:,.;]*[-a-z0-9+&@#\/%=~_|]/i", $website))
        {
        $websiteErr = "*Invalid URL";
        }
        }
        // Comment filled validation //
        if(empty($_POST["comment"]))
        {
        $commentErr = "";
        }
        else
        {
        $comment = test_input($_POST["comment"]);
        }
        
        // Gender filled validation //
        if(empty($_POST["gender"]))
        {
        $genderErr = "**Gender is empty";
        }
        else
        {
        $gender = test_input($_POST["gender"]);
        }
        }
        
        // Create function for security purpose //
        function test_input($data){
        $data = trim($data);
        $data = htmlspecialchars($data);
        return $data;
        }
        
        ?>
        <div class="center">
            <h1>Application form</h1>
            <h1 style="color: red;">*Required Filleds....</h1>
            <form action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>"method = "POST"><br>
                <label> Name: </label>
                <input type="text" name="name" autocomplete ="off">
                <span class="error">*<?php echo $nameErr;?></span><br><br>
                <label> E-mail: </label>
                <input type="pass" name="email"autocomplete ="off">
                <span class="error">*<?php echo $emailErr;?></span><br><br>
                <label> website: </label>
                <input type="text" name="website"autocomplete ="off">
                <span class="error"><?php echo $websiteErr;?></span><br><br>
                
                <label> comment: </label>
                <textarea name ="comment" cols="20" rows="5"></textarea>
                <span class="error"><?php echo $commentErr;?></span><br><br>
                <br><br>
        Gender:<input type="radio" name="gender"<?php if(isset($gender) && $gender =="Male")echo "checked";?> value="Male">Male
        <input type="radio" name="gender" <?php if(isset($gender) && $gender =="Female")echo "checked";?> value="Female">Female
        <input type="radio" name="gender" <?php if(isset($gender) && $gender =="Other")echo "checked";?> value="Other">Other
        <span class="error">*<?php echo $genderErr;?></span><br><br>
        <input type="submit" name="submit">
            </form>
        </div>
        <?php
        echo "<h2>Your Input:</h2>";
        echo $name;
        echo "<br>";
        echo $email;
        echo "<br>";
        echo $website;
        echo "<br>";
        echo $comment;
        echo "<br>";
        echo $gender;
        ?>
        
    </body>
</html>