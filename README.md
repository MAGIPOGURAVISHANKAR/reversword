# reversword
def reseversword(s):     s=s.split()     out=[]     for i in range(len(s)):         out.append(s.pop())     return" ".join(out)      s=input("Enter the String : ") print(reversewords(s))
