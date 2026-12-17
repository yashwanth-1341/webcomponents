commit 9cad2c42230839afd8e5f1723a09f5f376cc3d2c
Author: GDamyanov <georgi.damianov93@gmail.com>
Date:   Tue Dec 15 16:13:02 2026 +0200

    fix(ui5-daypicker): aria-roledescription is trasnlatable (#14364)
    
    Currently the value in aria-roledescription was generated with hardcoded text. When a user runs a screen reader in a non-English locale (e.g. German), the screen reader switches to English pronunciation mid-sentence, resulting in incomprehensible output. Now the value is translatable and using key literal defined in messagebundle.properties
