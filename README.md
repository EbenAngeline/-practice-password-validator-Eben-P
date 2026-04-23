const readlineSync = require('readline-sync');
let password;
let hasMinimumLength = false;
let hasUpperCase = false;
let hasNumber = false;
do {
    password = readlineSync.question("Please enter a password: ");
    hasMinimumLength = false;
    hasUpperCase = false;
    hasNumber = false;
    if (password.length >= 8) {
        hasMinimumLength = true;
    }
    for (let i = 0; i < password.length; i++) {
            const char = password[i];
            if(char>='A' && char<='Z'){
                hasUpperCase=true;
            }   
            if(char>='0' && char<='9'){
                hasNumber=true;
            }   }
if(!hasMinimumLength || !hasUpperCase || !hasNumber){
    console.log("Password must be at least 8 characters long, contain an uppercase letter, and a number. Please try again.");
}}while(!hasMinimumLength || !hasUpperCase || !hasNumber);
console.log("congratulations! Your password meets the requirements.");#  practice-password-validato

