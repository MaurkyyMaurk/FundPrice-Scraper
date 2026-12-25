import requests
from bs4 import BeautifulSoup
from fake_useragent import UserAgent
import time
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

session = requests.Session()
session.mount("https://", HTTPAdapter(max_retries=Retry(total=3, backoff_factor=2)))

ua = UserAgent(platforms='desktop')
fundlist = []
currprice = []

# INPUT-FILE DEPENDENT
avgprice = []
spentlist = []
shareslist = []

# OUTPUT I GUESS
growthrate = []
growthprice = []

# EXTRACTION DATABASE (to be developed)
tag = []
classes = []

def menu():
    print("Welcome!\n[1] Access Prices of Target Funds of my Feeder Funds\n[2] Input Shares\n[3] End Application")
    return

def extraction(link): # link must be a string, WORKS FOR FINANCE TIME
    agent = ua.random
    try:
        res = session.get(link, headers={"User-Agent": agent}, timeout=15)
    except requests.exceptions.RequestException as e:
        print("Could not load", link, "-", type(e).__name__)
        fundlist.append("UNAVAILABLE: " + link)
        currprice.append(None)
        return
    soup = BeautifulSoup(res.content,'html.parser')
    extracted = False
    # IF FINANCIAL TIMES
    name = soup.find('h1',class_='mod-tearsheet-overview__header__name mod-tearsheet-overview__header__name--large')
    price = soup.find('span', class_='mod-ui-data-list__value')
    if price and name and extracted == False:
        fundlist.append(name.contents[0])
        currprice.append(price.contents[0])
        extracted = True
    elif extracted == False:
        name = soup.find('a',href="daily_navpu_details.php?fund_id=450&bank_id=31")
        if name:
            price = name.parent.next_sibling.next_sibling.next_sibling.next_sibling

    if price and name and extracted == False:
        fundlist.append(name.contents[0])
        currprice.append(price.contents[0])
        extracted = True
    elif extracted == False:
        name = soup.find('a',href="daily_navpu_details.php?fund_id=571&bank_id=39")
        if name:
            price = name.parent.next_sibling.next_sibling.next_sibling.next_sibling

    if price and name and extracted == False:
        fundlist.append(name.contents[0])
        currprice.append(price.contents[0])
        extracted = True
    if not extracted:
        fundlist.append("UNAVAILABLE: " + link)
        currprice.append(None)

def processinput():
    inputfile = open("sharesinput.txt",'r')
    lines = inputfile.readlines()
    for i in range(len(W_list)): # SETTING UP
        avgprice.append(0)
        spentlist.append(0)
        shareslist.append(0)
        growthrate.append(0)
        growthprice.append(0)
    
    for i in range(len(lines)): # UPDATE SPENTLIST AND SHARESLIST
        if i%3 == 0:
            # this selects the shit, this should reset per 3-loop
            fund = int(lines[i])
        elif i%3 == 1:
            # this is the amount of money spent, use spentlist
            spentlist[fund] = spentlist[fund] + float(lines[i])
        else:
            shareslist[fund] = shareslist[fund] + (float(lines[i-1])/float(lines[i])) # This should have the number of shares per fund

    for i in range(len(avgprice)): # UPDATE AVERAGE PRICE
        if shareslist[i] != 0 and currprice[i] is not None: # Checks if there is an input.
            avgprice[i] = spentlist[i]/shareslist[i] # (Amount of Money Spent) / ((Amount of Money Spent)/Share Price))
            growthrate[i] = ((float(currprice[i])/float(avgprice[i])) - 1)*100
            growthprice[i] = spentlist[i]*(float(currprice[i])/float(avgprice[i]))

            avgprice[i] = round(avgprice[i],2)
            growthrate[i] = round(growthrate[i],2)
            growthprice[i] = round(growthprice[i],2)

active = True
# ATRAM Stuff except for Asian Multi-Asset
W_list = []
W_list.append("https://uitf.com.ph/daily_navpu.php?bank_id=31") # Asian Multi-Asset 5 -> 0
W_list.append("https://markets.ft.com/data/funds/tearsheet/charts?s=LU0100598878:USD") # Global Consumer Trends 0 -> 1
W_list.append("https://markets.ft.com/data/funds/tearsheet/charts?s=LU0106831901:USD") # Financials Fund 1 -> 2
W_list.append("https://markets.ft.com/data/funds/tearsheet/charts?s=LU0882574055:USD") # Healthcare Fund 2 -> 3
W_list.append("https://markets.ft.com/data/funds/tearsheet/charts?s=LU2533096108:USD") # Global Infrastructure Fund 3 -> 4
W_list.append("https://markets.ft.com/data/funds/tearsheet/charts?s=LU1046421795:USD") # Technology Fund 4 -> 5
W_list.append("https://uitf.com.ph/daily_navpu.php?bank_id=39") # Manulife Semiconductors 6

# FUNDS BASED ON NON-FINANCIAL TIMES
# https://www.schroders.com/en-hk/hk/individual/fund-centre/?language=en&location=hk&channel=individual&clientId=schdr&clientVersion=v1&externalId=SCHDR_F00000MIS4&r=%2Ffund%2FSCHDR_F00000MIS4%2F&fundName=Schroder-Asian-Asset-Income-Fund-C-Accumulation-USD  
# ^ Multi Asset Asian Fund (REQUIRE SELENIUM PROBABLY)
# https://rampver.com/offers/mutual-funds/funds/fund-details.html?fundmanagercode=ATRAM&fid=2"
# ^ Alpha Opportunity Fund (COMPATIBLE (?) WITH CURRENT SYSTEM)

for i in W_list:
    extraction(i)
    time.sleep(1)

while active:
    menu()
    Sel_Option = input()
    if Sel_Option == "1":
        processinput()
        print("Here are the prices")
        for i in range(len(fundlist)):
            print(fundlist[i])
            print("Current Price: " + str(currprice[i]) + " USD")
            print("Average Price Bought: " + str(avgprice[i]) + " USD")
            print("Bought Value: " + str(spentlist[i]) + " PHP")
            print("Current Value in PHP: " + str(growthprice[i]) + " PHP")
            print("Profit in %: " + str(growthrate[i]) + " %")
            print("----------------------------")
    elif Sel_Option == "2":
        print(" What asset did you procure?")
        for i in range(len(fundlist)):
            print("[",i,"]"," ",fundlist[i],sep="")
        fundselected = input()
        print("How much did you buy?")
        moneyinput = input()
        print("At what price?")
        priceinput = input()
        inputfile = open("sharesinput.txt","a")
        inputfile.write(fundselected)
        inputfile.write("\n")
        inputfile.write(moneyinput)
        inputfile.write("\n")
        inputfile.write(priceinput)
        inputfile.write("\n")
        inputfile.close()
    elif Sel_Option == "3":
        active = False
    else:
        print("TS INVALID")
