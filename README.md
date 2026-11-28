# Payment Verification API (Laravel)

A Laravel API that verifies payments from Ethiopian banks and mobile money: **CBE**, **Bank of Abyssinia (BOA)** and **Telebirr**. Send a transaction ID, or upload a screenshot of the receipt and the API reads it with Gemini OCR, then returns whether the payment is real along with its details.

This is the PHP/Laravel version of my [FastAPI payment verification service](https://github.com/Ayalwm/payment_verification). It is set up to deploy on Railway (`railway.json`).

## Quick Start

1. **Install dependencies:**

    ```bash
    composer install
    ```

2. **Setup environment:**

    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

3. **Add your Gemini API key to `.env`:**

    ```env
    GEMINI_API_KEY=your-actual-api-key-here
    ```

4. **Start the server:**
    ```bash
    php artisan serve
    ```

## API Endpoints

-   `GET /` - API overview
-   `POST /api/cbe/verify` - CBE verification
-   `POST /api/boa/verify` - BOA verification
-   `POST /api/telebirr/verify` - Telebirr verification
-   `POST /api/image/cbe/verify` - CBE image verification
-   `POST /api/image/boa/verify` - BOA image verification
-   `POST /api/image/telebirr/verify` - Telebirr image verification

## Requirements

-   PHP 8.2+
-   Composer
-   Chrome/Chromium (for Telebirr)
-   Gemini API key (for image processing)

## Project structure

```
app/Http/Controllers/   CBE, BOA, Telebirr and image-verification controllers
app/Services/           One service per provider + ImageProcessor (Gemini OCR)
routes/api.php          API routes
```
