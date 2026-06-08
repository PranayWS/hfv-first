# Fort View Hotel Website

Static website for Fort View Hotel.

## Replace these before publishing

In `index.html`:

- `YOUR_WEB3FORMS_ACCESS_KEY`
- `YOUR_RAZORPAY_PAYMENT_LINK`
- Booking.com link
- MakeMyTrip link
- Airbnb link
- Google Maps link
- Phone / WhatsApp if needed

## Images

Put your real images here:

- `assets/images/hero-fort.jpg`
- `assets/images/room-1.jpg`
- `assets/images/fort-view.jpg`

## GCP VM + Nginx deploy

```bash
sudo apt update
sudo apt install nginx -y
sudo rm -rf /var/www/html/*
sudo cp -r ~/fort-view-hotel-website/* /var/www/html/
sudo systemctl restart nginx
```

Open your VM external IP in browser.
