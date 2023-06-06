### # Čia talpinu retai naudojamą bet reikalingą info apie administravimo įpatumus:

_Ką daryti kai AD vartotojo aplankas tampa **TEMP?**_

1. Prisijungti -> local administrator accountu.
2. Eiti į **regedit** per run commandą.
3. Surasti kelią: **HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WindowsNT\currentVersion\ProfileList**
4. Išskleisti.
5. Ištrinti **.bak**  profilus kurie yra saraše.
6. Pereiti prie disko **C:** ir ištrinti **temp** aplanką.
7. Restartuotis ir prisijungti domain vartotoju.
Jai nepadės tai vėl ištrinti ir pridėti vartotoją domene.  
