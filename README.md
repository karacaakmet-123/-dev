Python 3.14.3 (tags/v3.14.3:323c59a, Feb  3 2026, 16:04:56) [MSC v.1944 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> def asal_mi(n):
...     if n < 2:
...         return False
...     for i in range(2, int(n**0.5) + 1):
...         if n % i == 0:
...             return False
...     return True
... 
... isim = input("İsim girin: ")
... tc = input("TC kimlik numarasını girin: ")
... 
... # Son iki haneyi al
... son_iki = int(tc[-2:])
... 
... # Asal kontrolü
... if asal_mi(son_iki):
...     sehir = "Hakkari"
... else:
...     sehir = "İstanbul"
... 
... print(f"{isim} {sehir}'e gidiyor.")
... 
İsim girin: Ahmet karaca
TC kimlik numarasını girin: 10520448188
Ahmet karaca İstanbul'e gidiyor.
>>> 
>>># -dev
