# AKILLI-GUVENLIK-KAPISI-VE-VERI-STANDARDiZASYONU

print("AKILLI GUVENLIK KAPISI")

rol = input("Rolünüzü giriniz: ")
rol = rol.lower()

if rol == "yonetici":
    print("Erisim izni verildi.")
    print("Hos Geldiniz Sayin Yonetici.")

elif rol == "personel":
    guvenlik = int(input("Guvenlik derecenizi giriniz: "))

    if guvenlik >= 3:
        print("Erisim izni verildi.")
        print("Laboratuvar alanina hos geldiniz.")

    else:
        print("Erisim engellendi.")
        print("Yetersiz guvenlik derecesi.")

else:
    print("Hatali rol tanimlamasi!")
    print("Guvenlik protokolu devreye girdi.")
