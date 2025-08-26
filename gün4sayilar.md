# Kullanıcıdan tek input ile sayı listesi alacağız. Kullanıcı sayıları
# boşluk ile ayıracak. Sayı olmayanları dahil etmeden toplamını
# hesaplayacağız.
# > Sayılar : 12 1 8 99 aa u 3
# Toplam 123
girdi = input("Sayılar: ")  # Kullanıcıdan tek satır giriş
parcalar = girdi.split()    # Boşluklardan ayır

toplam = 0
for p in parcalar:
    if p.isdigit():         # Sadece rakamlardan oluşuyorsa
        toplam += int(p)    # Sayıya çevir ve ekle

print("Toplam", toplam)