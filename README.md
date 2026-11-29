# 2-dars-uyga-vaziyfa


1. Dastur foydalanuvchining yoshini so'raydi.
Agar yosh 18 dan kam yoki unga teng bo'lsa, u holda chiqish: "Siz o'qishingiz kerak."
Agar yosh 18 dan katta bo'lsa, lekin 50 dan kam yoki unga teng bo'lsa - "Siz ishlashingiz kerak"
Agar yosh 50 dan katta bo'lsa, lekin 59 dan kam yoki unga teng bo'lsa - "Siz yaqinda nafaqaga chiqasiz"
Agar yoshi 59 dan ortiq, lekin 110 dan kam bo'lsa - "Siz nafaqaxo'rsiz".
Agar foydalanuvchi haqiqiy bo'lmagan yoshga kirsa, nima ko'rsatilishi kerakligini ham o'ylab ko'ring. Masalan, 1200?

user = int(input("yoshingizni kiriting!"))
if  user<=18: 
    print("siz oqishingiz kerak")
elif  18 < user <=49:
    print("ishla pul top ")
elif 50 < user <=59:
    print("tez orada nafaqa")
elif 60 < user <=109:
    print("nafaqaga chiqganinggiz bilan tabriklaymiz")
elif user <=110:
    print("bu notogri yosh")
else:
    print("hayotta yashang")
2. 1 dan 12 gacha butun sonni oladigan va oy nomi va kunlar sonini qaytaruvchi dastur tuzing.

fasl = int(input("oylarni raqamda kiriting!"))
if fasl == 1 or fasl == "yanvar":
    print("30 kunlik yanvar ")
elif  fasl == 2 or fasl == "fevral":
    print("29 kunlik fevral ")   
elif  fasl == 3 or fasl == "mart":
    print("31 kunlik mart")   
elif  fasl == 4 or fasl == "aprel":
    print("30 kunlik aprel ")   
elif  fasl == 5 or fasl == "may":
    print("31 kunlik may ")   
elif  fasl == 6 or fasl == "iyun":
    print("30 kunlik iyun ")   
elif  fasl == 7 or fasl == "iyul":
    print("31 kunlik iyul ")   
elif  fasl == 8 or fasl == "avgust":
    print("31 kunlik avgust ")   
elif  fasl == 9 or fasl == "sentabr":
    print("30 kunlik sentabr ")   
elif  fasl == 10 or fasl == "oktabr":
    print("31 kunlik oktabr ")   
elif  fasl == 11 or fasl == "noyabr":
    print("30 kunlik noyabr ")   
elif  fasl == 12 or fasl == "dekabr":
    print("31 kunlik dekabr ")   

3. Foydalanuvchidan uchta raqamni so'raydigan va mos keladigan raqamlar sonini chop etadigan dastur yozing.

son = int(input("son kiriting"))
if son == 4:
    print("davom eting") 
elif son == 2:
    print("davom etting")
elif son== 6:
    print("davom eting")
elif son==0:
    print("mavjud emas")

4. * Dastur tuzingki, ikkita butun son berilganda, mahsulot 1000 dan kichik yoki unga teng bo'lsagina mahsulotini qaytaradi, aks holda o'z yig'indisini qaytaradi.

raqam1 = 20
raqam2 = 30

if raqam1*raqam2  <=1000:
    print("kopaytma 600 kichik")

raqam3=30
raqam4=40

if raqam3+raqam4  <=1000:
    print("70 juda  kichik")
5. *Agar foydalanuvchi kiritgan raqam beshga karrali bo‘lsa, “Salom”ni ko‘rsatish uchun dastur yozing, aks holda “Xayr” deb chop eting.

maqsad = int(input("son kiriting"))

if maqsad == (5,10,15,20,25,30,35,40,45,50,):
    print("salom")
else:
    print("hayr")

6. *Foydalanuvchidan bir yilni so‘rab, yil kabisa yil yoki yo‘qligini aniqlaydigan dastur tuzing.Grigoriy kalendariga ko‘ra, agar uning soni 4 ga karrali bo‘lsa, lekin 100 ga karrali bo‘lmasa, yoki 400 ga karrali bo’lsa, o’sha yil kabisa yili hisoblanadi

yil= int(input("yil hisoblash"))
if yil=="4 " and yil != "100" and yil=="400":
    print("yil kabisa")



