
# CryptoPlay Arena - Full Platform Structure

## Pages
- `/`: Dashboard (Balance, Game selection)
- `/games/dice`: Dice Game
- `/games/plinko`: Plinko Game
- `/games/mines`: Minesweeper Game
- `/games/blackjack`: Blackjack Game
- `/admin`: Admin Panel

## Components
- `/components/Games/DiceGame.js`
- `/components/Games/PlinkoGame.js`
- `/components/Games/MinesGame.js`
- `/components/Games/BlackjackGame.js`
- `/components/Balance/BalanceDisplay.js`
- `/components/Bonus/DailyLoginBonus.js`

## Backend API
- `/api/auth/[...nextauth].js`: Authentication
- `/api/user-balance.js`: Fetch User Balance
- `/api/adjust-balance.js`: Adjust Balance After Game
- `/api/claim-daily-bonus.js`: Claim Daily Login Bonus

## Features Integrated
- Fully functional in-game gambling (Dice, Plinko, Mines, Blackjack)
- Balance tracking per user (MongoDB backend)
- Daily Login Bonus system
- Admin controls for user management
