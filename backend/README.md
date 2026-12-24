# WalnutIQ ML Worker & Dataset Engine (`backend/`)

This folder inside `walnutIQ-Web-app` isolates heavy **Admin, Scraping, CLIP Auto-Classification, Labeling, and YOLO Model Training** processes away from the grower-facing **Expo Mobile App** (`../WalnutIQ/`).

## How It Works

1. **`backend/server.py` (FastAPI Background Worker on `http://localhost:8000`)**:
   - Runs background subprocesses for:
     - `backend/yolo/dataset_builder/1_scrape_images.py` (Bing / Flickr / DuckDuckGo image scraper)
     - `backend/yolo/dataset_builder/2_clip_filter_and_classify.py` (`ultralytics/CLIP` zero-shot filter)
     - `backend/yolo/dataset_builder/3_prepare_for_labeling.py` (`labelImg` launcher & train/val/test splitter)
     - `backend/yolo/dataset_builder/4_import_walnutdata_hf.py` (`1wuming/WalnutData` Hugging Face importer)
     - `backend/yolo/scripts/train.py` & `backend/yolo/scripts/export_weights.py`
   - Stages exported `.pt` / `.tflite` weights and updates `manifest.json` in `WALNUTIQ_WEIGHTS_DIR`, falling back automatically to sibling `../WalnutIQ/weights/` when present, else `./weights/`.
   - Streams live stdout logs, dataset counts, and `manifest.json` health to the **Admin & ML Studio Web Portal**.

2. **Start the Background Server (from `walnutIQ-Web-app/`)**:
   ```bash
   pnpm run bg-worker
   ```
   (or `python backend/server.py`)

3. **Open the Admin & Dataset Web Portal (Shared Clerk & Convex)**:
   ```bash
   pnpm dev
   ```
   Then navigate to `http://localhost:5173`.

