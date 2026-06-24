Shell Scripting Interview Questions & Answers
1. Basics
What is a Shell?

A shell is a command-line interpreter that acts as an interface between the user and the operating system.

Examples:

Bash
Sh
Ksh
Zsh
What is a Shell Script?

A shell script is a file containing shell commands executed sequentially.

#!/bin/bash
echo "Hello World"
How do you run a shell script?
chmod +x script.sh
./script.sh

or

bash script.sh
Difference between sh and bash
sh	bash
Original Bourne Shell	Bourne Again Shell
Limited features	Advanced features
No arrays	Supports arrays
POSIX standard	Bash-specific extensions
2. Variables and Input
How do you define variables?
name="John"
age=25

Access:

echo "$name"
How do you read user input?
read name
echo "Hello $name"
Difference between $var, ${var}, and "$var"
name="John"
$var
echo $name

Simple variable expansion.

${var}

Useful when concatenating text:

echo "${name}_test"
"$var"

Preserves spaces.

name="John Doe"
echo "$name"

Without quotes:

echo $name

becomes:

John Doe

and may undergo word splitting.

3. Conditionals
if Statement
if [ $num -gt 10 ]
then
    echo "Greater"
else
    echo "Smaller"
fi
Numeric Comparisons
Operator	Meaning
-eq	Equal
-ne	Not Equal
-lt	Less Than
-le	Less Than Equal
-gt	Greater Than
-ge	Greater Than Equal

Example:

if [ "$a" -lt "$b" ]
String Comparisons
if [ "$a" = "$b" ]
if [ "$a" != "$b" ]
case Statement
case $choice in
1)
    echo "One"
    ;;
2)
    echo "Two"
    ;;
*)
    echo "Invalid"
    ;;
esac
4. Loops
for Loop
for i in {1..5}
do
    echo $i
done
while Loop
count=1

while [ $count -le 5 ]
do
    echo $count
    ((count++))
done
until Loop
count=1

until [ $count -gt 5 ]
do
    echo $count
    ((count++))
done
5. Functions
Define and Call Function
greet() {
    echo "Hello $1"
}

greet "Alice"
Can Functions Return Values?

Shell functions return exit codes (0–255).

myfunc() {
    return 10
}

myfunc
echo $?

For larger values:

add() {
    echo $(($1 + $2))
}

result=$(add 10 20)
6. File Handling
Check if File Exists
if [ -f file.txt ]
then
    echo "Exists"
fi
Check if Directory Exists
if [ -d mydir ]
then
    echo "Directory exists"
fi
Read File Line by Line
while IFS= read -r line
do
    echo "$line"
done < file.txt
Find Files
find . -name "*.txt"
Search Text
grep "error" logfile.log
7. String Handling
Length of String
str="Hello"

echo ${#str}

Output:

5
Substring
str="HelloWorld"

echo ${str:0:5}

Output:

Hello
Replace String
str="apple banana"

echo ${str/banana/orange}

Output:

apple orange
8. Arrays (Bash)
Create Array
arr=("one" "two" "three")
Access Element
echo ${arr[0]}
All Elements
echo ${arr[@]}
Array Length
echo ${#arr[@]}
9. Redirection and Pipes
Redirect Output
ls > file.txt

Overwrite file.

Append Output
ls >> file.txt
Redirect Errors
command 2> error.log
Redirect Both stdout and stderr
command > output.log 2>&1
Pipes
cat file.txt | grep error

Passes output of first command as input to second.

10. Exit Status

Every command returns an exit status.

echo $?
Code	Meaning
0	Success
Non-zero	Failure

Example:

ls file.txt
echo $?
11. Process Management
Run Background Process
sleep 100 &
Get PID of Background Process
sleep 100 &
echo $!
Find Process
ps -ef | grep nginx

or

pidof nginx
12. Cron Jobs

Edit cron:

crontab -e

Example:

0 2 * * * /home/user/backup.sh

Runs daily at 2 AM.

Cron format:

Minute Hour Day Month Weekday Command
Frequently Asked Practical Interview Programs
1. FizzBuzz
for ((i=1;i<=100;i++))
do
    if (( i%15 == 0 ))
    then
        echo "FizzBuzz"
    elif (( i%3 == 0 ))
    then
        echo "Fizz"
    elif (( i%5 == 0 ))
    then
        echo "Buzz"
    else
        echo $i
    fi
done
2. Reverse a String
str="hello"

echo "$str" | rev
3. Palindrome Check
str="madam"

revstr=$(echo "$str" | rev)

if [ "$str" = "$revstr" ]
then
    echo "Palindrome"
else
    echo "Not Palindrome"
fi
4. Factorial
read n

fact=1

for ((i=1;i<=n;i++))
do
    fact=$((fact*i))
done

echo $fact
5. Largest Number in Array
arr=(4 8 2 9 1)

largest=${arr[0]}

for i in "${arr[@]}"
do
    if [ $i -gt $largest ]
    then
        largest=$i
    fi
done

echo $largest
6. Fibonacci Series
n=10

a=0
b=1

for ((i=0;i<n;i++))
do
    echo $a

    temp=$((a+b))
    a=$b
    b=$temp
done
7. Count Lines, Words, Characters
wc filename.txt
8. Backup Script
#!/bin/bash

src=/data
dest=/backup/backup_$(date +%F).tar.gz

tar -czf "$dest" "$src"
9. Disk Usage Monitoring
usage=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

if [ "$usage" -gt 80 ]
then
    echo "Disk usage exceeded 80%"
fi
10. Error Handling Best Practices
#!/bin/bash

set -euo pipefail

trap 'echo "Error occurred at line $LINENO"' ERR
What do these options mean?
set -e

Exit on first error.

set -u

Treat undefined variables as errors.

set -o pipefail

Fail pipeline if any command fails.

Top 10 Shell Scripting Interview Questions (Very Common)
Difference between sh and bash.
Difference between $* and $@.
Difference between > and >>.
Difference between "$var" and $var.
How do you handle errors in shell scripts?
How do you pass arguments to a shell script?
Explain pipes and redirection.
What is the purpose of awk, sed, grep, and cut?
How do you schedule scripts using cron?
Write a script to process a log file and extract errors.

These questions cover the majority of shell scripting interviews for Linux Administrator, DevOps Engineer, SRE, Production Support, Middleware, and Automation Engineer roles.




These are classic Shell Scripting and logic interview problems. Here are concise Bash solutions and explanations.

1. FizzBuzz

Print numbers 1–100. Multiples of 3 → Fizz, 5 → Buzz, both → FizzBuzz.

for ((i=1; i<=100; i++))
do
    if (( i % 15 == 0 ))
    then
        echo "FizzBuzz"
    elif (( i % 3 == 0 ))
    then
        echo "Fizz"
    elif (( i % 5 == 0 ))
    then
        echo "Buzz"
    else
        echo "$i"
    fi
done
2. Reverse a String
Method 1: Using rev
str="hello"
echo "$str" | rev

Output:

olleh
Method 2: Without rev
str="hello"
revstr=""

for ((i=${#str}-1; i>=0; i--))
do
    revstr="$revstr${str:$i:1}"
done

echo "$revstr"
3. Reverse an Array
arr=(1 2 3 4 5)

for ((i=${#arr[@]}-1; i>=0; i--))
do
    echo "${arr[i]}"
done

Output:

5
4
3
2
1
4. Check Palindrome
read -p "Enter string: " str

rev=$(echo "$str" | rev)

if [ "$str" = "$rev" ]
then
    echo "Palindrome"
else
    echo "Not Palindrome"
fi

Example:

madam
Palindrome
5. Factorial of a Number
read -p "Enter number: " n

fact=1

for ((i=1; i<=n; i++))
do
    fact=$((fact*i))
done

echo "Factorial = $fact"

Example:

5
Factorial = 120
6. Largest Number in an Array
arr=(5 9 2 15 1)

largest=${arr[0]}

for num in "${arr[@]}"
do
    if [ "$num" -gt "$largest" ]
    then
        largest=$num
    fi
done

echo "Largest = $largest"

Output:

Largest = 15
7. Smallest Number in an Array
arr=(5 9 2 15 1)

smallest=${arr[0]}

for num in "${arr[@]}"
do
    if [ "$num" -lt "$smallest" ]
    then
        smallest=$num
    fi
done

echo "Smallest = $smallest"

Output:

Smallest = 1
8. Remove Duplicates from an Array
arr=(1 2 3 2 4 1 5)

unique=($(printf "%s\n" "${arr[@]}" | sort -u))

echo "${unique[@]}"

Output:

1 2 3 4 5
Preserve Original Order
arr=(1 2 3 2 4 1 5)

declare -A seen

for item in "${arr[@]}"
do
    if [[ -z ${seen[$item]} ]]
    then
        echo "$item"
        seen[$item]=1
    fi
done

Output:

1
2
3
4
5
9. Check if Two Strings are Anagrams
str1="listen"
str2="silent"

s1=$(echo "$str1" | fold -w1 | sort | tr -d '\n')
s2=$(echo "$str2" | fold -w1 | sort | tr -d '\n')

if [ "$s1" = "$s2" ]
then
    echo "Anagrams"
else
    echo "Not Anagrams"
fi

Output:

Anagrams
10. Count Vowels in a String
read -p "Enter string: " str

count=$(echo "$str" | grep -o -i '[aeiou]' | wc -l)

echo "Vowels = $count"

Example:

hello world
Vowels = 3
11. Binary Search

Array must be sorted.

arr=(1 3 5 7 9 11 13)
target=9

low=0
high=$((${#arr[@]}-1))
found=0

while [ $low -le $high ]
do
    mid=$(((low+high)/2))

    if [ ${arr[$mid]} -eq $target ]
    then
        echo "Found at index $mid"
        found=1
        break
    elif [ ${arr[$mid]} -lt $target ]
    then
        low=$((mid+1))
    else
        high=$((mid-1))
    fi
done

[ $found -eq 0 ] && echo "Not Found"

Output:

Found at index 4

Time Complexity: O(log n)

12. Fibonacci (Iterative)
n=10

a=0
b=1

for ((i=0; i<n; i++))
do
    echo -n "$a "

    temp=$((a+b))
    a=$b
    b=$temp
done

echo

Output:

0 1 1 2 3 5 8 13 21 34

Time Complexity: O(n)

13. Fibonacci (Recursive)
fib() {
    n=$1

    if [ "$n" -le 1 ]
    then
        echo "$n"
    else
        a=$(fib $((n-1)))
        b=$(fib $((n-2)))
        echo $((a+b))
    fi
}

fib 10

Output:

55

Time Complexity: O(2ⁿ)