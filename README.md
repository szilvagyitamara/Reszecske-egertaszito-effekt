# Részecske Szöveg Animáció
Ez a projekt egy Canvas alapú animáció, amely a „Részecske Szöveg Animáció” feliratot több száz apró részecskéből építi fel. A részecskék az egér közelítésére széthúzódnak, majd amikor az egér eltávolodik, visszarendeződnek az eredeti pozíciójukba.
<p align="center">
  <img src="https://github.com/user-attachments/assets/ffe5d489-d8c5-47f7-a7ca-7039949567eb" width="45%">
  <img src="https://github.com/user-attachments/assets/f334fe58-f6de-43ae-aeed-ecd1c66e8631" width="45%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/3198067c-8159-4802-b88d-767891e317bc" width="45%">
  <img src="https://github.com/user-attachments/assets/80f268f3-e7d1-489c-868c-6f77e2789874" width="45%">
  
</p>
Canvas és rajzolási környezet létrehozása:
<p>
  <img src="https://github.com/user-attachments/assets/23244e6a-2584-418e-ae26-bf26dbd145de" " width="45%">
</p>

- Lekéri a canvas elemet.
- Létrehozza a 2D rajzolási környezetet.
- A willReadFrequently gyorsítja a pixeladat‑olvasást.

<p>Egér objektum és részecsketömb:</p>
<p>
  <img src="https://github.com/user-attachments/assets/df46d763-1867-43d8-adbb-7061fd45e440" " width="45%">
</p>

- particles: ide kerül minden részecske
- mouse: tárolja az egér pozícióját és a hatókör sugarát

<p>Szöveg kirajzolása a canvasre:</p>
<p>
  <img src="https://github.com/user-attachments/assets/d6174c3c-b3c2-4bd2-b577-08da7bda950c" " width="45%">
</p>

- A canvas közepére kirajzolja a „Részecske Szöveg Animáció” (A képen AXIS van irva...) feliratot
- Ez a felirat nem látszik, csak alap a részecskékhez

<p>Pixeladatok kiolvasása:</p>
<p>
  <img src="https://github.com/user-attachments/assets/58b813fb-8e64-4343-a978-b0cb0a3f2fec" " width="45%">
</p>

- Kiolvassa a teljes canvas minden pixelét
- A data tömb RGBA értékeket tartalmaz
- Ahol a pixel nem átlátszó, ott részecske lesz

<p>Részecskék létrehozása a szöveg alapján:</p>
<p>
  <img src="https://github.com/user-attachments/assets/122aa9ad-140a-4819-8e4f-0e113ec65952" " width="45%">
</p>

- A pixel alfa értéke (+3) jelzi, hogy a szöveg része‑e
- Ha igen → új Particle objektum jön létre
- A részecske eredeti helye a szöveg pixelének helye

<p>Particle osztály – a részecskék működése:</p>

- Konstruktor:
  
<p>
  <img src="https://github.com/user-attachments/assets/e0b33270-2df9-4557-bf05-64f709993172" " width="45%">
</p>

- A részecske eredeti helye
- Ide fog visszatérni, ha az egér nincs közel

- draw() – kirajzolás:
<p>
  <img width="679" height="58" alt="image" src="https://github.com/user-attachments/assets/0d4a3722-748c-4260-8589-d6f0529d866f" "width="45%" />
</p>

- Zöld neon pontként rajzolja ki a részecskét

  - update() – mozgás és fizika
- Kiszámolja a távolságot az egértől
- Ha közel van → eltaszítja
- Ha távol → visszahúzza az eredeti helyére
- Ez adja a széthulló és visszarendeződő hatást.

  <p>Animációs ciklus:</p>
  <p>
    <img width="717" height="152" alt="image" src="https://github.com/user-attachments/assets/0f3e3d98-b38e-43ac-a9f6-b497c5312645" />
  </p>

- Minden képkockában törli a vásznat"
- Újrarajzolja az összes részecskét
- Folyamatos, sima animációt hoz létre

  <p>Egérkövetés:</p>
  <p>
    <img width="680" height="130" alt="image" src="https://github.com/user-attachments/assets/afbfe7be-966b-47a3-b167-48376029b10a""width="45%"/>
  </p>

  - Folyamatosan frissíti az egér pozícióját
  - A részecskék ehhez igazodnak

<p>Reszponzív újrarajzolás:</p>    
<p>
  <img width="603" height="59" alt="image" src="https://github.com/user-attachments/assets/cf99dd75-9d57-45ab-8639-bfeea0149b24" "width="45%"/>
</p>

- Ablakméret változáskor újrarajzolja a szöveget
- A részecskék új helyeket kapnak
