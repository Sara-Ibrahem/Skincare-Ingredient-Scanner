# SkinScan – Skincare Ingredient Scanner

Mobile app that extracts the ingredient list from a skincare product label using on-device OCR.

**Senior project:** Automated Extraction of Skincare Product Ingredients Using Image Processing and Optical Character Recognition (OCR)

## Demo

https://github.com/user-attachments/assets/8d012ae7-0183-4876-b729-0cc486a64f4f

## Features

- Take a photo of a label or pick one from the gallery
- On-device text recognition with Google ML Kit
- Detects where the ingredient section starts and ends
- Corrects common OCR mistakes with a local INCI dictionary
- Removes duplicate ingredients

## How it works

Photo → Google ML Kit OCR → ingredient section parsing → dictionary correction → clean ingredient list

## Tech stack

React Native, Expo (Expo Router), TypeScript, Google ML Kit (`react-native-mlkit-ocr`)

## Project structure

- `artifacts/mobile/app/` – app screens
- `artifacts/mobile/app/results.tsx` – OCR and ingredient parsing
- `artifacts/mobile/assets/ingredients.json` – correction dictionary

## Running the app

ML Kit is a native module, so the app needs a development build (it does not run in Expo Go).
