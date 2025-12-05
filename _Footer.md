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

---

## **4. Click “Save Page”**
Bottom-right of the editor.

✔ Your Operation Guide will now show **Step 2: Start the Processor**  
✔ Sidebar will update automatically  
✔ You don’t need to add a footer unless you want to  

---

# ✅ **You’re Done!**

Once you click **Save**, your Operation Guide will fully include the processor startup instructions.

If you'd like, I can:

- Add a **Step 3 and Step 4 formatting** to match the clean style  
- Add icons or separators for a more professional look  
- Add screenshots from Unraid to improve clarity  

Just let me know.

