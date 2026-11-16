Welcome to the tessdata_contrib wiki!

## Notes on Sámi training

Several Sámi OCR datasets, synthetic image generators, and digitized page collections are available for training OCR models across North, South, Lule, and Inari Sámi.

1. Ready-to-Use OCR Pipelines & Synthetic Data Generators

• Språkbanken Synthetic Text Image Pipeline. The National Library of Norway (NLN) released a dedicated tool for generating synthetic Sámi OCR training images. You can find the generation scripts in the Språkbanken synthetic_text_images GitHub repository], which renders text from the CC-BY 3.0 licensed SIKOR corpus into line-level images.
• Pre-trained Models & Reference Datasets. NLN’s research team published OCR Models for Sámi Languages, which includes fine-tuned Tesseract, TrOCR (Sprakbanken/trocr_smi_pred_synth), and Transkribus models trained on 485,407 words of printed Sámi books and newspapers. Their accompanying NoDaLiDa 2025 paper on ACL Anthology details how they combined manually transcribed pages (GT-Sámi), machine-annotated pages (Pred-Sámi), and synthetic data.

2. Real Digitized Page Images (Libraries & Archives)

• National Library of Norway (NB.no). Holds the largest collection of digitized Sámi books, newspapers, and periodicals. Many public-domain items allow page-by-page image downloads alongside baseline ALTO XML/OCR text, which you can manually correct for ground-truth training.
• National Library of Finland (Digi.kansalliskirjasto.fi). Offers open access to digitized historical newspapers and journals via the National Library of Finland Digital Collections, including early Sámi-language publications (such as Sápmelaš). High-resolution page images and raw OCR exports are available for pre-1940 issues.

3. Clean Text Corpora (For Synthetic Data Generation)

If you want to generate your own synthetic page layouts or line crops using tools like TextRecognitionDataGenerator (TRDG) or the Språkbanken scripts, use these clean text sources to preserve Sámi diacritics (á, č, đ, ŋ, š, ŧ, ž)
• SIKOR Corpus. Maintained by UiT The Arctic University of Norway and the Sámi Parliament, the SIKOR North Saami corpus on DataverseNO (along with companion South, Lule, and Inari Sámi collections) provides millions of clean tokens across fiction, news, and administrative texts.
• Giellatekno / Divvun Repositories. The UiT Giellatekno text portal and Divvun GitHub repositories host gold-standard text files specifically used as out-of-domain evaluation benchmarks for Sámi OCR.
• Northern Sámi Wikipedia. You can download full XML text dumps directly from Wikimedia Dumps (sewiki) to generate clean plain-text training lines.