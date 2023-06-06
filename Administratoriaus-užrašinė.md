Čia talpinu retai naudojamą bet reikalingą info apie administravimo įpatumus:

_Ką daryti kai AD vartotojo aplankas tampa **TEMP?**_
Prisijungti -> local administrator accountu.
Eiti į **regedit** per run commandą.
Surasti kelią: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WindowsNT\currentVersion\ProfileList
Išskleisti.
Ištrinti **.bak**  profilus kurie yra saraše.
Pereiti prie disko **C:** ir ištrinti **temp** aplanką.
Restartuotis ir prisijungti domain vartotoju.
Jai nepadės tai vėl ištrinti ir pridėti vartotoją domene.  
