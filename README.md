# Fleck Free Pricing

The page people open. It holds no rates: they load from a private database after Google sign-in.

- `config.js`: the Supabase address and publishable key (both safe to be public)
- `index.html`: the calculator
- `assets/`: Fleck Free's proposal pictures
- `vendor/`: Word export (docx, MIT) and Supabase sign-in (MIT)

Never add the setup SQL file, the secret key or any rates to this repository.
