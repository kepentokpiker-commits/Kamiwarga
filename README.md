# Kamiwarga
```
Kamiwarga/
├── .github/
│   └── workflows/
│       └── kamiwarga-linux.yml      # Workflow utama (yang sudah kamu pakai)
├── ko/
│   ├── modules.config               # Config fragment: paksa CONFIG_* jadi =m (opsional)
│   └── modules.list                 # Daftar nama file .ko yang mau diambil/di-zip (opsional)
├── scripts/
│   └── fix-susfs-statfs.sh          # Sudah dipanggil di workflow kamu saat ENABLE_SUSFS=true
└── add-on/                          # Opsional: kalau kamu pakai addon lokal (blacklist/bbrv3/dll)
    └── addons/
```
