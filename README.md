# Simple AI Chatbot in Python

def chatbot():
    print("Chatbot: Hello! I am your chatbot. Type 'bye' to exit.")

    while True:
        user_input = input("You: ").lower()

        if user_input in ["hi", "hello"]:
            print("Chatbot: Hi there! How can I help you today?")
        elif user_input in ["how are you", "how are you doing"]:
            print("Chatbot: I'm doing great! Thanks for asking.")
        elif "your name" in user_input:
            print("Chatbot: I'm a simple AI chatbot made in Python.")
        elif user_input == "bye":
            print("Chatbot: Goodbye! Have a great day.")
            break
        else:
            print("Chatbot: Sorry, I don't understand that.")

# Run the chatbot
chatbot()
