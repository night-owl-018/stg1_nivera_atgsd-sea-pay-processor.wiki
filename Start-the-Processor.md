# Starting the Processor

The Sea Pay Processor runs as a batch job. This means it processes all PDF files inside the `/inputs` directory, writes results to `/outputs`, and then automatically stops. Starting the processor simply means running the Docker container so it can execute this workflow.

---

## Starting the Processor on Unraid

1. Place all Sea Duty Certification Sheets into your input share:
   ```
   /mnt/user/SeaPayInput
   ```

2. Go to the **Unraid Docker** tab.

3. Find the container named **SeaPayProcessor**.

4. Click **Start**.

Unraid will run the processor immediately. When it finishes, the container stops on its own. All processed files will appear in:

```
/mnt/user/SeaPayOutput
```

---

## Starting the Processor Using Docker CLI

If you prefer to run the processor manually via command line:

```bash
docker run --rm \
  -e SEA_PAY_INPUT=/inputs \
  -e SEA_PAY_OUTPUT=/outputs \
  -e SEA_PAY_TEMPLATE=/templates/NAVPERS_1070_613_TEMPLATE.pdf \
  -v /mnt/user/SeaPayInput:/inputs \
  -v /mnt/user/SeaPayOutput:/outputs \
  -v /mnt/user/SeaPayTemplates:/templates \
  seapay-processor
```

When this command finishes, the run is complete and all outputs are written to the mapped output folder.

---

## What Happens When the Processor Starts

When the container starts, the system automatically:

1. Scans the `/inputs` folder  
2. Reads each PDF  
3. Performs OCR extraction  
4. Parses ships, dates, and events  
5. Validates entries  
6. Generates:
   - Valid NAVPERS 1070/613 PDFs  
   - Strike-out PDFs for invalid entries  
   - Summary TXT files  

The container exits automatically after finishing the batch.

---

## Rerunning the Processor

If you add more documents or correct a file:

1. Place the new or corrected sheet into the input folder  
2. Start the processor again  

The system will overwrite previous outputs for the same person automatically.

---

## Notes

- The processor does **not** monitor folders continuously.
- It runs one full batch each time you start the container.
- You may run it as many times as needed.
