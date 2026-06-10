# LAB 2 : Calculateur d'impôts locaux : Saisie, traitement et affichage

## 📝 Contexte et But du Lab
L'objectif de ce laboratoire est de créer une application Android permettant de calculer le montant total des impôts locaux d'une habitation. Le calcul se basera sur les critères suivants :
* Le **nom** du propriétaire.
* La **surface de la maison** (en m²).
* Le **nombre de pièces**.
* La **présence ou non d'une piscine**.

---

## 🚀 Guide Opérationnel Étape par Étape

### Étape 1 — Création de l'interface (XML)
Dans `res/layout/activity_main.xml` :
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="[http://schemas.android.com/apk/res/android](http://schemas.android.com/apk/res/android)"
    android:layout_width="match_parent" android:layout_height="match_parent"
    android:orientation="vertical" android:padding="20dp">

    <TextView android:layout_width="match_parent" android:layout_height="wrap_content"
        android:text="Calcul des impôts locaux" android:textSize="24sp" android:textStyle="bold" android:gravity="center" android:layout_marginBottom="24dp"/>

    <EditText android:id="@+id/edit_nom" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Nom du propriétaire" android:layout_marginBottom="12dp"/>
    <EditText android:id="@+id/edit_surface" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Surface (m²)" android:inputType="numberDecimal" android:layout_marginBottom="12dp"/>
    <EditText android:id="@+id/edit_pieces" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Nombre de pièces" android:inputType="number" android:layout_marginBottom="12dp"/>
    <CheckBox android:id="@+id/check_piscine" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Présence d'une piscine" android:layout_marginBottom="24dp"/>
    
    <Button android:id="@+id/btn_calculer" android:layout_width="match_parent" android:layout_height="wrap_content" android:text="Calculer l'impôt" android:layout_marginBottom="24dp"/>
    <TextView android:id="@+id/txt_resultat" android:layout_width="match_parent" android:layout_height="wrap_content" android:textSize="18sp" android:textStyle="bold" android:textColor="#D32F2F" android:gravity="center"/>
</LinearLayout>
