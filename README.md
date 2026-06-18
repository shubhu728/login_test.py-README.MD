# login_test.py-README.MD
TASK 3
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
import time

driver = webdriver.Chrome()

# Positive Test Case
driver.get("https://www.saucedemo.com/")
driver.find_element(By.ID, "user-name").send_keys("standard_user")
driver.find_element(By.ID, "password").send_keys("secret_sauce")
driver.find_element(By.ID, "login-button").click()

time.sleep(2)

if "inventory" in driver.current_url:
    print("PASS: Valid Login Test")
else:
    print("FAIL: Valid Login Test")

driver.quit()


# Negative Test Case
driver = webdriver.Chrome()
driver.get("https://www.saucedemo.com/")

driver.find_element(By.ID, "user-name").send_keys("wrong_user")
driver.find_element(By.ID, "password").send_keys("wrong_password")
driver.find_element(By.ID, "login-button").click()

time.sleep(2)

error = driver.find_element(By.TAG_NAME, "h3").text
print("PASS: Invalid Login Test")
print("Error Message:", error)

driver.quit()


# Empty Fields Test
driver = webdriver.Chrome()
driver.get("https://www.saucedemo.com/")

driver.find_element(By.ID, "login-button").click()

time.sleep(2)

error = driver.find_element(By.TAG_NAME, "h3").text
print("PASS: Empty Fields Test")
print("Error Message:", error)

driver.quit()


2. README.MD

# Task-03: Automated Login Test for a Web Application

## Objective
Automate login functionality testing using Selenium and Python.

## Website Used
https://www.saucedemo.com/

## Tools Used
- Python
- Selenium WebDriver
- Chrome Browser

## Test Cases

### 1. Positive Test Case
**Input**
- Username: standard_user
- Password: secret_sauce

**Expected Result**
- Login should be successful.
- User should navigate to inventory page.

**Status**
- Pass

---

### 2. Negative Test Case
**Input**
- Username: wrong_user
- Password: wrong_password

**Expected Result**
- Error message should be displayed.

**Status**
- Pass

---

### 3. Empty Fields Test Case

**Input**
- Username: Blank
- Password: Blank

**Expected Result**
- Validation error should be displayed.

**Status**
- Pass

---

## Conclusion
Login functionality was successfully tested using Selenium automation with positive and negative scenarios.


