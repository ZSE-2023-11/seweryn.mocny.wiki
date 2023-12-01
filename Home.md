# zdanie 4
```PHP
<?php
function hash_password($password) {
    $haskedPassword = hash('sha256', $password);
    return $haskedPassword;
}

$password_to_save = "hash_haslo";
$haskedPassword = hash_password($password_to_save);


function check_password($enteredPassword, $stored_password) {
    return hash('sha256', $enteredPassword) == $stored_password;
}

$enteredPassword = "hash_haslo";
$IsPassCorrect = check_password($enteredPassword, $haskedPassword);

if ($IsPassCorrect) {
    echo "Poprawne logowanie!";
} else {
    echo "Błędne hasło";
}

echo "Zaszyfrowane hasło: " . $haskedPassword;
?><?php
function hash_password($password) {
    $haskedPassword = hash('sha256', $password);
    return $haskedPassword;
}

$password_to_save = "hash_haslo";
$haskedPassword = hash_password($password_to_save);


function check_password($enteredPassword, $stored_password) {
    return hash('sha256', $enteredPassword) == $stored_password;
}

$enteredPassword = "hash_haslo";
$IsPassCorrect = check_password($enteredPassword, $haskedPassword);

if ($IsPassCorrect) {
    echo "Poprawne logowanie!";
} else {
    echo "Błędne hasło";
}

echo "Zaszyfrowane hasło: " . $haskedPassword;
?>
```
