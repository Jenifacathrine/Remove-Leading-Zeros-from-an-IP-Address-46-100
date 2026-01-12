# Remove-Leading-Zeros-from-an-IP-Address-46-100
import re

ip = "216.08.094.196"
string = re.sub(r'\.0+', '.', ip)
print(string)



