flowchart TD
    A[(&lt&ltشروع فاز ۱<br>F-22 Side Bay))] --> B[خدمه: بارگذاری AIM-9X روی<br>لانچر Trapeze در Side Bay]
    B --> C[خدمه: اتصال کابل‌های برق و داده<br>MIL-STD-1760 Interface]
    C --> D[خلبان: Power-On Sequence<br>سیستم‌های Avionics]
    D --> E[SMS: اجرای Comprehensive BIT]
    
    subgraph F [بررسی سیستم Side Bay]
        F1[SMS: بررسی سلامت دریچه‌های Side Bay]
        F2[SMS: بررسی سیستم Trapeze Launcher]
        F3[SMS: بررسی Helmet Cueing System]
        F4[SMS: بررسی Missile Interface Unit]
        F5[SMS: بررسی Sidewinder Acquisition System]
    end
    
    E --> F
    F --> G{SMS: تمام سیستم‌های Bay سالم؟}
    G -- خیر --> H[خطا: “SIDE BAY SYSTEM FAIL”<br>توقف فرآیند]
    G -- بله --> I{SMS: WonW == TRUE?}
    I -- خیر --> J[خطا: “WOW FAIL”]
    I -- بله --> K{SMS: Parking Brake == SET?}
    K -- خیر --> L[هشدار: “PARK BRK”]
    K -- بله --> M[SMS: فعال‌سازی باس 1760]
    M --> N[SMS: اسکن Side Bay]
    N --> O[Trapeze Launcher: پاسخ “Store Present”]
    O --> P[SMS: درخواست شناسایی سلاح]
    P --> Q[موشک AIM-9X: پاسخ “AIM-9X Block II”]
    Q --> R[SMS: Cryptographic Verification]
    R --> S[SMS: تطبیق با Loadout Configuration]
    S --> T{موشک معتبر است؟}
    T -- خیر --> U[علامت‌گذاری “Invalid”]
    T -- بله --> V[SMS: بررسی پیکربندی Bay]
    V --> W{پیکربندی صحیح؟}
    W -- خیر --> X[هشدار: “SIDE BAY CONFIG ERROR”]
    W -- بله --> Y[SMS: ثبت در Maintenance Log]
    Y --> Z[(&lt<<br>پایان فاز ۱))]

    style A fill:#004d40,color:white
    style Z fill:#004d40,color:white
    style F fill:#fff3cd
