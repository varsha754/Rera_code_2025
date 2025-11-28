# RERA Project Data Scraper

## Overview

This Jupyter Notebook automates the extraction of real estate project data from the **Maharashtra RERA (Real Estate Regulatory Authority)** website (`maharera.maharashtra.gov.in`). It uses web scraping techniques with Selenium, BeautifulSoup, and OCR to collect comprehensive project information including property details, promoter information, building specifications, and certificate data.

## Features

### Core Functionality
- **Automated Web Navigation**: Navigates the Maharashtra RERA portal using Selenium WebDriver
- **Advanced Form Handling**: Automatically fills search forms with division and district filters
- **CAPTCHA Solving**: Uses OpenCV and Tesseract OCR to automatically solve CAPTCHAs
- **PDF Certificate Extraction**: Decodes and extracts dates from base64-encoded PDF certificates
- **Multi-Tab Management**: Opens project details in new tabs while maintaining parent window context
- **Comprehensive Data Extraction**: Scrapes multiple data categories from complex HTML structures

### Data Extraction Categories
1. **Project Basic Information**
   - Registration Number & Date
   - Project Name, Location, Type
   - State, District, Taluka, Village
   - Pin Code & Boundaries (East, West, North, South)

2. **Property Details**
   - Survey Number
   - Total Land Area
   - Permissible Built-up Area
   - Sanctioned Built-up Area
   - Proposed Completion Date (Original & Revised)
   - Geographic Coordinates (Longitude, Latitude)

3. **Organization Details**
   - Promoter Information
   - Investor Details
   - Past Experience Records
   - Litigation Status

4. **Building Information**
   - Building-wise Details
   - BHK-wise Unit Summary
   - Parking Details by Building
   - Inventory Status (Sold/Unsold)

5. **Banking & Compliance**
   - Bank Name & IFSC Code
   - Bank Address
   - Certificate Dates
   - Complaint Details

## Requirements

### System Requirements
- **Python 3.7+**
- **Windows OS** (for Tesseract-OCR path configuration)
- **Chrome WebDriver** compatible with installed Chrome version

### Python Dependencies
```
pandas
selenium
beautifulsoup4
pytesseract
pillow
opencv-python (cv2)
PyPDF2
```

### External Tools
- **Tesseract-OCR**: Install from [GitHub Tesseract Release](https://github.com/UB-Mannheim/tesseract/wiki)
  - Default installation path: `C:\Program Files\Tesseract-OCR\tesseract.exe`

## Installation

1. **Install Python packages**:
   ```bash
   pip install pandas selenium beautifulsoup4 pytesseract pillow opencv-python PyPDF2
   ```

2. **Install Tesseract-OCR**:
   - Download the installer from the official repository
   - Use default installation path
   - Update the path in code if installed elsewhere:
     ```python
     pytesseract.pytesseract.tesseract_cmd = r"YOUR_TESSERACT_PATH\tesseract.exe"
     ```

3. **Download ChromeDriver**:
   - Download from [ChromeDriver](https://chromedriver.chromium.org/)
   - Ensure version matches your installed Chrome browser
   - Add to system PATH or specify in code

## Usage

### Basic Workflow

1. **Initialize WebDriver**:
   ```python
   driver = webdriver.Chrome()
   driver.maximize_window()
   ```

2. **Navigate to RERA Portal**:
   ```python
   driver.get("https://maharera.maharashtra.gov.in/")
   ```

3. **Perform Search**:
   - Clicks "Advance Search" link
   - Selects Division (e.g., Division 6)
   - Selects District (e.g., Mumbai Suburban)
   - Executes search query

4. **Extract Data**:
   - Solves CAPTCHA automatically using OCR
   - Extracts project details from modal and details pages
   - Saves data to CSV file

### Running the Script

```python
# Define page range to scrape
start_page = 274
last_page = 275

# Main loop to process pages
for page in range(start_page, last_page):
    url = f"https://maharera.maharashtra.gov.in/projects-search-result?...&page={page}"
    driver.get(url)
    df = solve_captcha_for_website(driver)
    df.to_csv("output_file.csv", index=False, mode='a', header=None)
```

## Key Functions

### `extract_certificate_dates(button, wait)`
- Opens certificate modal
- Decodes base64-encoded PDF data
- Extracts dates using regex patterns
- Returns dictionary with "Commencing From", "Leftmost Date", "Ending With"

### `process_captcha_with_opencv(image_path)`
- Preprocesses CAPTCHA image using OpenCV
- Applies grayscale conversion and thresholding
- Uses Tesseract OCR for text recognition
- Returns cleaned text string

### `clean_captcha(captcha_text)`
- Removes non-alphanumeric characters
- Prepares text for form submission

### `solve_captcha_for_website(driver, max_attempts=10)`
- Main orchestration function
- Handles multi-page project data extraction
- Manages CAPTCHA solving with retry logic
- Extracts comprehensive project details
- Returns pandas DataFrame with all collected data

### `extract_project_data(driver)`
- Extracts detailed project information
- Parses complex HTML using BeautifulSoup
- Collects building details, parking info, and bank details
- Handles multiple tables and nested structures

## Output Format

Data is saved to CSV files with the following structure:

| Column | Description |
|--------|-------------|
| Registration Number | RERA Registration ID |
| Project Name | Official project name |
| Project Location | Location details |
| Project Type | Residential/Commercial/Mixed |
| Organization | Developer/Promoter name |
| Total Land Area | Land area in sq. units |
| Sanctioned Builtup Area | Approved construction area |
| District, Taluka, Village | Geographic location |
| Longitude, Latitude | GPS coordinates |
| Certificate Dates | Commencing From, Ending With |
| bhk_details | Unit configuration details |
| building_details | Building-specific information |
| All_Parking_Details | Parking specifications per building |
| Bank Details | Bank Name, IFSC, Address |

## Configuration

### Modify Search Parameters

```python
# Change division (edit the XPATH or option value)
division_option = WebDriverWait(driver, 10).until(
    EC.element_to_be_clickable((By.XPATH, "//select[@id='edit-project-division']//option[@value='6']"))
)

# Change district
district_option = WebDriverWait(driver, 10).until(
    EC.element_to_be_clickable((By.XPATH, "//select[@id='edit-project-district']//option[text()='Mumbai Suburban']"))
)
```

### Change Output Path

```python
df.to_csv(r"C:\YOUR_PATH\output_file.csv", index=False, mode='a', header=None)
```

### Adjust Timeouts

```python
# WebDriverWait timeouts (seconds)
wait = WebDriverWait(driver, 20)  # Increase if pages load slowly

# Sleep delays for page transitions
sleep(5)  # Increase if needed for stability
```

## Error Handling

The script includes error handling for:
- **TimeoutException**: Elements not found within timeout period
- **NoSuchElementException**: Elements not present on page
- **ElementClickInterceptedException**: Click blocked by overlays
- **Invalid CAPTCHA**: Automatic retry up to max_attempts
- **Missing Optional Fields**: Gracefully defaults to None

## Performance Optimization

### For Large-Scale Scraping
- Adjust `max_workers` in ThreadPoolExecutor (commented code shows example)
- Implement concurrent processing across multiple pages
- Add data validation and deduplication

### Browser Optimization
- Headless mode (currently in commented code):
  ```python
  options.add_argument("--headless=new")
  ```
- Disable sandbox for faster execution:
  ```python
  options.add_argument("--no-sandbox")
  options.add_argument("--disable-dev-shm-usage")
  ```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| ChromeDriver version mismatch | Download matching version from chromedriver.chromium.org |
| Tesseract not found | Update pytesseract path to match installation location |
| CAPTCHA solving fails repeatedly | Manual entry option available; improve image preprocessing |
| Timeout errors | Increase WebDriverWait timeout or sleep delays |
| Missing data fields | Check website structure changes; update XPATH selectors |

## Limitations

- Dependent on RERA website structure (breaks if HTML changes)
- CAPTCHA solving accuracy ~85-95% (manual fallback available)
- Single-threaded by default (can be optimized with ThreadPoolExecutor)
- Requires active internet connection
- Browser automation can be slow for large datasets

## Future Enhancements

- Implement machine learning-based CAPTCHA solving
- Add multi-threading for faster page processing
- Create database backend instead of CSV files
- Add data validation and quality checks
- Implement proxy rotation for large-scale scraping
- Add logging system for monitoring and debugging

## Legal Notice

This tool is designed for research and automation purposes. Ensure compliance with:
- Website's Terms of Service
- Robots.txt file
- Local laws regarding web scraping
- RERA data usage policies

## Contact & Support

For issues or questions:
1. Check the troubleshooting section
2. Verify all dependencies are installed
3. Test CAPTCHA solving separately
4. Check RERA website for structural changes

## License

This project is provided as-is for educational and research purposes.

---

**Last Updated**: November 28, 2025  
**Python Version**: 3.7+  
**Platform**: Windows
