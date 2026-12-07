# bruce-rf-telemetry-analyzer

## ESP32-WROOM (Marauder Mini) — Butonsuz / Joysticksiz Kullanım

Bruce Firmware'in **Marauder Mini** profili, varsayılan olarak 5 adet aktif-LOW (GND'ye çekilince tetiklenen) yön/seçim tuşu bekler. ESP32-WROOM üzerinde özellikle **GPIO 34, 35, 36 ve 39** pinlerinde dahili pull-up direnci bulunmadığı için, bu pinler boşta (floating) bırakıldığında parazit algılar; menüde kendi kendine kayma yapar ve **WebUI Navigator** komutlarıyla çakışır.

Fiziksel buton veya joystick kullanmadan cihazı kararlı biçimde çalıştırmak ve doğrudan WebUI üzerinden kontrol etmek için, bu 5 pinin tamamı **10 kΩ pull-up dirençleri** ile **3.3V** hattına bağlanarak sürekli `HIGH` seviyesinde tutulmuştur:

| İşlev | ESP32-WROOM Pin | Bağlantı |
| :--- | :--- | :--- |
| **Enter / Select** | `GPIO34` | `10 kΩ` direnç → `3.3V` |
| **Yukarı (Up)** | `GPIO36 (VP)` | `10 kΩ` direnç → `3.3V` |
| **Aşağı (Down)** | `GPIO35` | `10 kΩ` direnç → `3.3V` |
| **Sağ (Right)** | `GPIO39 (VN)` | `10 kΩ` direnç → `3.3V` |
| **Sol / Geri (Left)** | `GPIO13` | `10 kΩ` direnç → `3.3V` |

> **Not:** Dirençlerin 3.3V uçları ortak bağlanabilir ancak GPIO uçları birbirinden ayrı olmalıdır. Kesinlikle 5V hattı kullanılmamalıdır.
```[cite: 6]

Klasörleri bu şekilde açtıktan sonra sırayla `firmware_mod` içine yaptığımız C++ değişikliklerini ve ana `README.md` dosyasını doldurabiliriz.

<FollowUp label="Klasörleri oluşturduktan sonra ana README.md dosyasını ve yapılan kod değişikliklerinin özetini hazırlamamı ister misin?" query="Evet, şimdi ana README.md dosyasını ve firmware_mod klasöründe anlatacağımız kod değişikliklerinin listesini hazırla."/>
