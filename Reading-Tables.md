Deliverable-1: Upload your script to GitHub and share the link.

 - 1 #!/bin/bash
 - 2 URL="http://10.0.17.47/Assignment.html"
 - 3
 - 4 curl -s "$URL" | tr -d '\n' | sed 's/<tr/\n<tr/g' | grep '<td>' | while read -r row; do
 - 5         rowvalues=($(echo "$row" | grep -oP '(?<=<td>).*?(?=</td>)' || true))
 - 6
 - 7         echo "${rowvalues[@]}"
 - 8 done
 - 9
- 10
