_Čia talpinu retai naudojamą bet reikalingą info apie Windows administravimo įpatumus:_


#### _Windows 11 instaliavimas be interneto arba nenorint kurti microsoft paskiros._

1. Instaliacijos pradžioje kai jau reikia įvesti vartotoją spaudžiam 
* --> **Shift + F10** ir į **CMD** įvedam komandą --> **OOBE\BYPASSNRO**

#### _Windows 11/10 aktivavimo patikrinimas ir atnaujinimas:_

Naudojam **CMD** arba **RUN**:
1. Komanda --> **slmgr.vbs /ato** (_licenzijos statusas_)
2. Komanda --> **slmgr.vbs /xpr** (_licenzijos trukmė_)
3. Komanda --> **slmgr.vbs /rearm** (_licenzijos perkrovimas/atnaujinimas_).

#### _MS Offiso klaida po Windows 10/11 atnaujinimo "Licenzijos klaida"_

1. Paleisti: **regedit**
2. Nueiti į: **HKey-Users\s-1-5-20**
3. Su pelės dešiniu klavišu pasirinkti: **Permissions**
4. Pridėti naują servisą: **Network Service**
5. Suteikti **Network Service** - pilną kontrolę (**full access**).

#### _Ką daryti kai AD vartotojo aplankas tampa **TEMP?**_

1. Prisijungti -> **local administrator** paskyra.
2. Eiti į **regedit** per run commandą.
3. Surasti kelią: **HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WindowsNT\currentVersion\ProfileList**
4. Išskleisti.
5. Ištrinti **.bak**  profilus kurie yra saraše.
6. Pereiti prie disko **C:** ir ištrinti **temp** aplanką.
7. Restartuotis ir prisijungti domain vartotoju.
Jai nepadės tai vėl ištrinti ir pridėti vartotoją domene.  

#### _AD vartotojo paskyroje uždraustų programų paleidimo leidimas_ (reikalingos administratoriaus teisės)


1. Paleisti: **regedit**
2. Nueiti į: **HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System**
* Rakto reikšmė turi būti --> **EnableLUA** = **0**
* Rakto reikšmė turi būti --> **FilterAdministratorToken** = **1**
