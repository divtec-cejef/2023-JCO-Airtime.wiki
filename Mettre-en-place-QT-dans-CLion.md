# Mise en place de QT dans CLion
## Options CMake
La toolchain CMake à besoin de savoir ou trouver les fichier nécessaire pour la compilation.

Pour ceci il faut aller dans les paramètres de CLion sous "Build, Execution, Deployement" > "CMake"
![image](https://github.com/divtec-cejef/2023-JCO-Airtime/assets/75910757/e8554578-aca1-4269-907f-f8a4a3241f02)

Dans le champs d'option additionnel CMake, ajoutez le paramètre suivant :
-DCMAKE_PREFIX_PATH=C:/Qt/6.4.3/mingw_64/lib/cmake
![image](https://github.com/divtec-cejef/2023-JCO-Airtime/assets/75910757/df326bc8-4728-4a2b-93e7-ec5dbcc3eb3b)

Vérifiez que la version de QT correspond dans le chemin.

## CMakeList.txt

 