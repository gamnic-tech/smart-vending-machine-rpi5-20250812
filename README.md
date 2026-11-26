# Smart Vending Machine

A DIY vending machine powered by a **Raspberry Pi**, a **servo motor** and a **touchscreen web interface**. The customer picks a language and a product, pays by scanning a **PayPal QR code**, and the Pi detects the payment by reading the PayPal notification email and then turns the servo to dispense the snack.

- Multi-language interface: English, Italiano, Español, Deutsch
- Works with a touchscreen, mouse, or a USB number pad (keys `1`-`4` and `9`)
- One servo dispenses multiple products (each product has its own angle)
- Payment detection through PayPal "payment received" emails (no PayPal API keys needed)
- Works on every Raspberry Pi model, including the Pi 5

> **Hobby project.** Read the [Limitations & security](#limitations--security) section before putting real money through it.

This might now work since I haven't tested in 1.5+ years but it hopefully does. Check out the video where I build + test it https://www.youtube.com/watch?v=ml6nJ1c-lis 

## How it works

```
Customer picks product ──> Screen shows PayPal QR + price
                                   │
Customer pays with PayPal ─────────┘
                                   ▼
PayPal sends a "payment received" email to your inbox
                                   ▼
The Pi checks your inbox over IMAP every 5 seconds
                                   ▼
Amount matches the price? ──> servo turns to that product's angle ──> snack falls
```

---

## Materials

### Electronics

| Part | Notes |
|------|-------|
| Raspberry Pi (3, 4, 5 or Zero 2 W) | Any model with Wi-Fi/Ethernet and the 40-pin header |
| microSD card (16 GB+) | With Raspberry Pi OS installed |
| Power supply for the Pi | Official one recommended |
| Hobby servo (e.g. SG90 or MG90S for light snacks, MG996R for heavier loads) | A continuous-rotation servo will **not** work; you need a normal 0-180° servo |
| 3 female-to-female jumper wires | Servo to Pi |
| *(Recommended)* separate 5 V power supply for the servo | Large servos can brown out the Pi if powered from it |
| Screen for the customer | Official Pi touchscreen, any HDMI monitor, or a tablet opening the web page |
| *(Optional)* USB number pad | The interface responds to keys `1`-`4` and `9` |

### Mechanical

You need to build the part that actually holds and releases the snacks (this project does not include a mechanical design). Ideas:

- A rotating paddle or flap attached to the servo horn that pushes a product off a shelf
- Two lanes (soda / chips) where the servo swings left to release one and right to release the other
- A cardboard, wood or 3D-printed cabinet

The servo moves to **45°** for soda and **135°** for chips and returns to **90°** (neutral). You can change these angles in `app.py`.

### Accounts

- A **PayPal** account that can receive payments (personal or business)
- An **email account** that receives your PayPal notification emails (**Gmail** is what this guide uses)

---

## Wiring

Power the Pi **off** before wiring.

| Servo wire | Typical colour | Raspberry Pi pin |
|------------|----------------|------------------|
| Signal | Orange / yellow / white | **GPIO 18** (physical pin 12) |
| Power (V+) | Red | **5 V** (physical pin 2 or 4) |
| Ground | Brown / black | **GND** (physical pin 6) |

If you use a separate servo power supply: connect the servo's red wire to the **external 5 V**, and connect the external supply's **ground to a Pi GND pin as well** (the grounds must be shared). Leave the Pi's 5 V pin unconnected to the servo in that case.

To use a different pin, set `SERVO_PIN` in your `.env` file (BCM numbering).

---

## Software setup

### 1. Install Raspberry Pi OS

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to flash **Raspberry Pi OS (64-bit)** onto the SD card. In the imager settings you can set Wi-Fi and enable SSH. Boot the Pi and update it:

```bash
sudo apt update && sudo apt full-upgrade -y
```

### 2. Get the project

```bash
git clone https://github.com/<your-username>/smart-vending-machine.git
cd smart-vending-machine
```

(Or download the ZIP from GitHub and unzip it.)

### 3. Install dependencies

Servo libraries come from apt; Flask comes from pip inside a virtual environment that can see the system packages:

```bash
sudo apt install -y python3-gpiozero python3-lgpio python3-venv
python3 -m venv --system-site-packages venv
source venv/bin/activate
pip install -r requirements.txt
```

### 4. Add your PayPal QR code

1. Open the PayPal app → **QR code** (or create a [PayPal.Me](https://www.paypal.me) link and generate a QR code from it).
2. Save it as **`static/paypal-qr.png`** in the project folder.

This file is listed in `.gitignore`, so you will not accidentally publish it. You can also add an optional logo as `static/logo.png`.

### 5. Set up the email account that reads PayPal notifications

The Pi reads the PayPal "payment received" emails that arrive in your inbox.

1. In PayPal, make sure **email notifications for payments received** are turned on (Settings → Notifications).
2. Use an email address that receives those notifications (a dedicated Gmail account just for the machine is a good idea).
3. For Gmail:
   1. Turn on **2-Step Verification** for the account.
   2. Create an **App Password** at <https://myaccount.google.com/apppasswords>. Use this 16-character password, **not** your normal Google password.
   3. IMAP access must be allowed. Gmail normally has it enabled; if login fails, check the account's forwarding/IMAP settings.
4. Other providers work too. Set `EMAIL_SERVER` and `EMAIL_PORT` in `.env` to that provider's IMAP settings.

### 6. Configure your settings

```bash
cp .env.example .env
nano .env
```

Fill in:

```
EMAIL_ADDRESS=your-address@example.com
EMAIL_PASSWORD=your-app-password
```

Never commit `.env`. It is already in `.gitignore`.

### 7. Run it

```bash
python app.py
```

Open **<http://localhost:5000>** on the Pi (or `http://<pi-ip-address>:5000` from another device on your network).

When it starts you should see `Servo initialized`. If the servo can't start (e.g. you're testing on a laptop), the app runs in **simulation mode** and just prints what the servo would do.

### 8. Test without PayPal first

Set this in `.env`:

```
TEST_MODE=true
```

Now every payment check succeeds, so you can test the interface and the servo angles without sending money. **Set it back to `false` before real use.**

---

## Customising

| What | Where |
|------|-------|
| Product names & prices | `PRODUCTS` in `app.py` **and** `products` in `templates/index.html` (keep both the same) |
| Servo angles per product | `PRODUCTS[...]["angle"]` in `app.py` |
| Neutral/rest angle | `NEUTRAL_ANGLE` in `app.py` |
| How long the servo holds position | `time.sleep(2)` in `dispense_product()` |
| Languages / text | `translations` in `templates/index.html` |
| Payment check interval | `5000` (milliseconds) in `startPaymentCheck()` in `templates/index.html` |
| Currency | Dollar signs in `templates/index.html`, and the `$` regex in `extract_amount()` in `app.py` |

To add a product, add it to `PRODUCTS` (with a price and angle), add it under its category in the `products` object in `index.html`, and add a button/translation if you want a new category.

---

## Start automatically on boot (optional)

Create `/etc/systemd/system/vending.service` (replace `YOUR_USER` with your Pi username and fix the path if you put the project elsewhere):

```ini
[Unit]
Description=Smart Vending Machine
After=network-online.target
Wants=network-online.target

[Service]
User=YOUR_USER
WorkingDirectory=/home/YOUR_USER/smart-vending-machine
ExecStart=/home/YOUR_USER/smart-vending-machine/venv/bin/python app.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vending.service
journalctl -u vending.service -f      # watch the logs
```

### Fullscreen kiosk (optional)

To show the interface fullscreen on the Pi's screen:

```bash
chromium-browser --kiosk --noerrdialogs http://localhost:5000
```

(On some versions of Raspberry Pi OS the command is `chromium`.) Add it to your desktop autostart to launch on boot.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Cannot determine SOC peripheral base address` | You're using the old `RPi.GPIO` library on a Pi 5. This project uses `gpiozero`, so make sure you installed `python3-gpiozero python3-lgpio` and are not importing `RPi.GPIO`. |
| App says it's in **simulation mode** | gpiozero isn't installed, or the venv can't see it. Recreate the venv with `--system-site-packages`. |
| `ERROR: EMAIL_ADDRESS and EMAIL_PASSWORD are not set` | You haven't created `.env`. Copy `.env.example` to `.env` and fill it in (or use `TEST_MODE=true`). |
| `Error checking emails: ... AUTHENTICATIONFAILED` | Wrong password. For Gmail use an **App Password** with 2-Step Verification enabled. |
| Payment never detected | Check the PayPal email arrives in the **inbox** (not spam), is from `paypal.com`, has "sent you" / "payment received" / "you've got money" in the subject, and contains the exact price (e.g. `$2.50`). Payments that arrived **before** the app started are ignored on purpose. |
| QR code box says "QR code missing" | Add your image at `static/paypal-qr.png`. |
| Servo jitters or the Pi reboots | Use a separate 5 V supply for the servo and share the ground with the Pi. |
| Servo goes to the wrong position | Adjust the angles in `PRODUCTS`, and check the servo horn is mounted at 90° in neutral. |
| Servo doesn't move at all | Check wiring (signal on GPIO 18 / pin 12), power, and that it's a 0-180° servo. |
| Page doesn't load from another device | Use the Pi's IP (`hostname -I`) with port `5000` and make sure both devices are on the same network. |

---

## Limitations & security

This is a hobby/learning project, **not** a hardened payment system. Know what it does and doesn't do:

- **Payment detection is based on email.** It matches the *amount* only; it doesn't know *who* paid. If two people pay the same amount, either can trigger a dispense, and someone can pay for a cheap product and the machine won't tie it to their selection.
- **Email can be spoofed.** The app trusts emails whose sender contains `paypal.com`. A determined attacker who can send mail to your inbox might fake a payment.
- **The `/dispense` endpoint has no authentication.** Anyone who can reach the web server on your network can trigger a dispense directly. Run it only on a trusted/private network, never expose port 5000 to the internet.
- **Prices are sent from the browser.** The server trusts the amount in the request.
- **No refunds / inventory tracking / sold-out handling** is built in.
- Don't commit `.env` or your QR code. Use a **dedicated email account** with an App Password for the machine, so that nothing important is at risk if the Pi is compromised.

Pull requests that improve these (per-order tokens, server-side prices, auth, inventory) are very welcome.

---

## Project structure

```
smart-vending-machine/
├── app.py               # Flask server, servo control, PayPal email checking
├── templates/
│   └── index.html       # Touchscreen interface
├── static/
│   └── README.md        # Put paypal-qr.png (and optional logo.png) here
├── requirements.txt
├── .env.example         # Copy to .env and fill in
├── .gitignore
├── LICENSE
└── README.md
```

## License

MIT - see [LICENSE](LICENSE). Replace `<YOUR NAME>` in the license file with your name (or remove it) before publishing.
