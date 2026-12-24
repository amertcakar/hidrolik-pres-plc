# Hidrolik Pres

CODESYS'te ladder ile yazdığım çift el kumandalı pres programı. Stajda hidrolik üretimini gördükten sonra PLC öğrenirken yaptım. Yapay zekâdan da yardım aldım.

![Ladder](docs/ladder.png)

Hepsi: [ladder.pdf](docs/ladder.pdf)

## Nasıl çalışıyor

Pompa çalışırken iki butona aynı anda basılınca pres hızlı iner, parçaya yaklaşınca yavaşlar. Basınç gelince 2 saniye bekler, yukarı çıkar ve sayaç bir artar.

- Tek elle çalışmaz, butonlardan biri bantlanırsa da çalışmaz.
- İnerken el çekilirse yukarı döner, parça sayılmaz.
- Acil stopa basılırsa veya hareket ederken kapak açılırsa durur. Reset atılmadan çalışmaz.
- 10 saniyede basınç gelmezse arızaya geçer.

`Pres` kontrol programı. `Simulasyon` ise presin yerine geçiyor, konumu ve basıncı o hesaplıyor. Bu yüzden cihaz olmadan denenebiliyor.

## Denemek için

1. `hidrolikpres.project` dosyasını CODESYS ile açın (V3.5 SP19).
2. Online > Simulation'ı açıp Login ve Start yapın.
3. `GVL` içinde `StartButon`'u TRUE yapıp geri FALSE yapın. Sonra `SolButon` ve `SagButon`'u birlikte TRUE yapın.

Görev süresi 20 ms olmalı. Gerçek makinede denenmedi.
