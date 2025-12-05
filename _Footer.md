---

## Step 2: Start the Processor

The Sea Pay Processor runs as a batch job. When you start the container, it reads everything inside `/inputs`, processes all files, writes outputs, and then stops automatically.

### Starting the Processor on Unraid

1. Place your PDFs into:
2. Go to the **Unraid Docker** tab  
3. Find **SeaPayProcessor**  
4. Click **Start**

All output files will appear in:

---

### Starting the Processor Using Docker CLI

```bash
docker run --rm \
  -e SEA_PAY_INPUT=/inputs \
  -e SEA_PAY_OUTPUT=/outputs \
  -e SEA_PAY_TEMPLATE=/templates/NAVPERS_1070_613_TEMPLATE.pdf \
  -v /mnt/user/SeaPayInput:/inputs \
  -v /mnt/user/SeaPayOutput:/outputs \
  -v /mnt/user/SeaPayTemplates:/templates \
  seapay-processor

