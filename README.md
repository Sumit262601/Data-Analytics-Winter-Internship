# Netflix Dataset Cleaning Report

## 1. Project Overview

This project focuses on cleaning and preparing the Netflix titles
dataset in Microsoft Excel. The purpose of data cleaning is to improve
data quality, make the dataset consistent, and prepare it for analysis.

## 2. Dataset Information

-   **Dataset:** Netflix Titles
-   **File format:** CSV (original), XLSX (cleaned working file)
-   **Tool used:** Microsoft Excel
-   **Main fields:** `show_id`, `type`, `title`, `director`, `cast`,
    `country`, `date_added`, `release_year`, `rating`, `duration`,
    `listed_in`, and `description`

Add the original dataset source link and the OneDrive link to your
cleaned Excel workbook here.

-   **Original Dataset Source:** ![Row data](Image/row_data.png)
-   **Cleaned Excel File:** ![Cleaned data](Image/cleaned_data.png)

## 3. Data Cleaning Process

The following checks and cleaning steps were used. Keep only the steps
that were actually completed in the workbook, and update the cleaning
log to match.

1.  **Checked for duplicate records:** Used Excel's **Data → Remove
    Duplicates** feature to identify and remove exact duplicate rows, if
    any were found.
2.  **Checked for blank cells:** Used **Home → Find & Select → Go To
    Special → Blanks** to locate missing values. Missing values were
    filled only where an appropriate replacement was known.
3.  **Standardized text values:** Checked spelling differences and used
    **Find and Replace** to correct verified variations.
4.  **Standardized dates:** Formatted the `date_added` column
    consistently as `DD-MM-YYYY`, after checking that Excel interpreted
    the values as dates correctly.
5.  **Checked numeric values:** Ensured `release_year` was stored as a
    number with zero decimal places.
6.  **Reviewed column names:** Corrected column headings only where the
    intended name was clear. Uncertain columns were checked before
    renaming.

**Note:** Do not change missing values to `Unknown` automatically if the
correct value is not known. Keep genuinely unavailable information
clearly identified.

## 4. Cleaning Log

Record the changes actually made to the dataset in the Excel workbook's
`Cleaning_Log` sheet.

  ------------------------------------------------------------------------
                    No. Column / Area    Issue Found      Action Taken
  --------------------- ---------------- ---------------- ----------------
                      1 Duplicate        Checked for      Record whether
                        records          repeated rows    any duplicates
                                                          were removed

                      2 Blank cells      Checked for      Record the
                                         missing values   columns and
                                                          replacements, if
                                                          any

                      3 Text values      Checked spelling Record each
                                         and inconsistent verified
                                         labels           correction

                      4 `date_added`     Date format may  Standardized to
                                         be inconsistent  `DD-MM-YYYY`, if
                                                          applicable

                      5 `release_year`   Checked data     Formatted as a
                                         type and number  number, if
                                         format           applicable

                      6 Column headings  Checked for      Record only
                                         typing errors    headings that
                                                          were corrected
  ------------------------------------------------------------------------

## 5. Business Questions

The cleaned dataset can be explored to answer these questions:

1.  How many Movies and TV Shows are available on Netflix?
2.  Which country has the highest number of Netflix titles?
3.  Which year has the highest number of released titles?
4.  What are the most common genres available on Netflix?
5.  What is the distribution of Netflix content based on ratings?

## 6. Before-and-After Evidence

Add screenshots from your Excel workbook to show the dataset before and
after cleaning.

-   **Before cleaning:** ![Row data](Image/row_data.png)
-   **After cleaning:** ![Cleaned data](Image/cleaned_data.png)

## 7. Conclusion

The dataset was reviewed and prepared in Excel by checking for
duplicates, missing values, inconsistent text, date formatting, numeric
formatting, and column-heading issues. The cleaning log documents the
changes made. The cleaned workbook can now be used to explore the
business questions listed above.

------------------------------------------------------------------------

**Submission checklist**

-   [ ] Cleaned Excel workbook saved in `.xlsx` format
-   [ ] Cleaning log completed with the actual changes made
-   [ ] Before-cleaning screenshot added
-   [ ] After-cleaning screenshot added
-   [ ] Business questions included
-   [ ] Original dataset source link added
-   [ ] Cleaned Excel file sharing link added
