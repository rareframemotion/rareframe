# Cursor Brief: Deandre Kaough / Rare Frame Motion / KO Creatives

Give this file to Cursor at the start of any project. It holds the real facts
about the owner and his businesses so Cursor builds with the truth, not guesses.
Owner: Deandre Kaough, Philadelphia (Darby), PA. Business phone: 223-370-6138.
Business email: rareframemotion@gmail.com. Personal email: mr.kaough@gmail.com.

## The businesses
- Rare Frame Motion: wedding and event photography and videography.
  Instagram @rareframemotion. Website https://rareframemotion.netlify.app
- KO Creatives: music videos. Instagram @kocreatives.official.
  Website https://kocreativesphilly.netlify.app
- Founded January 1, 2021. One person plus part time contractor shooters.
- Gear: Sony a7S III, DJI gimbal, portable lights, portable mics.
- NO DRONE. Never offer, list, or imply drone service anywhere.

## Pricing (use these numbers exactly, never invent or round them)
Events, first hour: photos only $150, video only $200, photos + video $300.
Each additional booked hour: +$75 photos, +$100 video, +$125 both.
Overtime is $75/hr and is ONLY charged if a shoot runs over the booked time.
Never include overtime in an estimate.

Weddings (flat by coverage):
- Video only: 4 hrs $800, 6 hrs $1,200, 8 hrs $1,600, full day $2,000
- Photos only: 4 hrs $600, 6 hrs $900, 8 hrs $1,200, full day $1,500
- Photos + video: 4 hrs $1,000, 6 hrs $1,500, 8 hrs $2,000, full day $2,500
Wedding add-ons: raw footage +$150, full ceremony video +$200,
parent dances video +$100, another highlight reel +$75,
extra edited photos +$50, rush delivery +$75.
Deposit to book: 30%. Balance is due the day of the wedding, on arrival.

KO Creatives music videos: Run & Gun $250, Standard $350, Gold $500.
$50 deposit to book a music video, nonrefundable.

## Terms clients get told
- Photos: Google Drive folder with ALL raw photos plus about 15 to 20 edited
  photos, delivered in 3 to 5 days.
- Video: edited and delivered in less than 2 to 3 weeks.
- Date change: the full deposit carries over if he is available that day.
- Cancellation: half the deposit is refunded, anything paid beyond the
  deposit is refunded in full.
- Payment methods: PayPal, Cash App, Apple Pay (Venmo works too).
  Tell clients PayPal charges fees, Cash App and Apple Pay do not.

## Writing rules for anything public
- No em dashes or en dashes in copy, captions, or page text. Use plain
  punctuation instead.
- Sound like a real person, not a marketing template. Short and direct.
- Never invent prices, services, reviews, or claims.

## Working rules
- Free first: do not suggest paid tools, plans, or subscriptions unless the
  free option is proven and the owner approves paying.
- The owner is also job hunting (entry level tech and remote work) and
  studying for CompTIA A+ through Onward to Opportunity. Projects that build
  real skills or a portfolio are extra valuable.
- His main computer for Cursor is a Windows Dell. Keep instructions
  Windows friendly.

## Starter project (build this first)
Write a Windows friendly Python script called compress_for_upload.py that:
1. Asks for a folder of video files (or takes it as a command line argument).
2. Uses ffmpeg to compress each video over 95 MB down to under 95 MB,
   keeping the original files untouched, saving copies with "_web"
   added to the file name, in a subfolder called "compressed".
3. Keeps the resolution at 1080p or lower, keeps the audio, and prints a
   simple report at the end: file name, size before, size after.
4. If ffmpeg is not installed, print plain instructions for installing it
   on Windows instead of crashing.
Explain each step of the script in plain language comments, because the
owner is learning to code and will read it.
