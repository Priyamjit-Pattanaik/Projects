import random
def deal_card():
    cards=[11,2,3,4,5,6,7,8,9,10,10,10,10]
    card=random.choice(cards)
    return card
def calculate_score(cards):
    if sum(cards)==21 and len(cards)==2:
        return 0
    if 11 in cards and sum(cards)>=21:
        cards.remove(11)
        cards.append(1)   
    return sum(cards)
def play_game():
    user_cards=[]
    computer_cards=[]
    is_game_over=False
    for cards in range(2):
        user_cards.append(deal_card())
        computer_cards.append(deal_card())
    print(f"Computers first card is {computer_cards[0]}")
    while is_game_over==False:
        computer=calculate_score(computer_cards)
        user=calculate_score(user_cards)
        if user==0 or computer==0 or user>21 or computer>21 :
            print(f"The user score is {user_cards} and the computers score is {computer_cards}")
            print("Game ended")
            is_game_over=True

        else:
            print(f"The user score is {user_cards} and the computers score is {computer_cards}")
            continuation=(input("Do you want to continue the game y/n")).lower()
            if continuation=="y":
                user_cards.append(deal_card())
                if computer<17:
                    computer_cards.append(deal_card())

            else:
                is_game_over=True
        
    def compare():
        if computer>21 or user==0 or user==21:
            print("user wins")
        elif user>21 or computer==0 or computer==21:
            print("Computer wins")
        elif user == computer:
            print("its a draw")
        else:
            if computer>user:
                print("computer wins")
            else:
                print("user wins")
    if is_game_over==True:
        compare()
while (input("Do you want to continue the game y/n: ")).lower()=="y":
    print("\n"*100)
    play_game()
