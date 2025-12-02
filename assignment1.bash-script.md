#! /bin/bash
 2 clear
 3
 4 # filling courses.txt
 5 bash courses.bash
 6
 7 courseFile="courses.txt"
 8
 9 function displayCoursesofInst(){
10
11 echo -n "Please Input an Instructor Full Name: "
12 read instName
13
14 echo ""
15 echo "Courses of $instName :"
16 cat "$courseFile" | grep "$instName" | cut -d';' -f1,2 | \
17 sed 's/;/ | /g'
18 echo ""
19
20 }
21
22 function courseCountofInsts(){
23
24 echo ""
25 echo "Course-Instructor Distribution"
26 cat "$courseFile" | cut -d';' -f7 | \
27 grep -v "/" | grep -v "\.\.\." | \
28 sort -n | uniq -c | sort -n -r 
29 echo ""
30
31 }
32
33 # TODO - 1
34 function courseLocation(){
35
36     echo -n "Please enter a location (e.g., JOYC 310): "
37     read location
38     echo ""
39
40     echo "Courses in $location:"
41     
42     grep ";$location;" "$courseFile" | \
43         cut -d';' -f1,2,3,4,7 | \
44         sed 's/;/ | /g'
45
46     echo ""
47 }
48
49
50 # TODO - 2
51 function availableCourses(){
52
53     echo -n "Enter a course code prefix (e.g., SEC): "
54     read code
55     echo ""
56
57     echo "Courses with available seats for $code:"
58     
59     grep "^$code" "$courseFile" | \
60         awk -F';' '$6 > 0' | \
61         cut -d';' -f1,2,3,4,5,6,7 | \
62         sed 's/;/ | /g'
63
64     echo ""
65 }
66
67
68 while :
69 do
70         echo ""
71         echo "Please select and option:"
72         echo "[1] Display courses of an instructor"
73         echo "[2] Display course count of instructors"
74         echo "[5] Exit"
75
76         read userInput
77         echo ""
78
79         if [[ "$userInput" == "5" ]]; then
80                 echo "Goodbye"
81                 break
82
83         elif [[ "$userInput" == "1" ]]; then
84                 displayCoursesofInst
85
86         elif [[ "$userInput" == "2" ]]; then
87                 courseCountofInsts
88
89         # TODO - 3 Display a message, if an invalid input is given
90         else
91     echo "Invalid option. Please try again."
92 fi
93
94         fi
95 done
96
