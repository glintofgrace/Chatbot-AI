# College Management System Chatbot
# A comprehensive chatbot to handle student queries about fees, timetables, admissions, etc.

import re
import datetime
from typing import Dict, List, Any
import json

class CollegeChatbot:
    def __init__(self):
        self.college_data = self.load_college_data()
        self.conversation_history = []
        
    def load_college_data(self) -> Dict[str, Any]:
        """Load all college-related data"""
        return {
            'college_info': {
                'name': 'Tech University',
                'established': '1995',
                'location': 'Tech City, State 12345',
                'type': 'Private University',
                'accreditation': 'NAAC A+ Grade'
            },
            
            'fee_structure': {
                'undergraduate': {
                    'Computer Science': {
                        'tuition': 15000,
                        'hostel': 8000,
                        'mess': 5000,
                        'library': 500,
                        'sports': 300,
                        'other': 1200,
                        'total': 30000
                    },
                    'Mechanical Engineering': {
                        'tuition': 12000,
                        'hostel': 8000,
                        'mess': 5000,
                        'library': 500,
                        'sports': 300,
                        'other': 1200,
                        'total': 27000
                    },
                    'Electrical Engineering': {
                        'tuition': 12000,
                        'hostel': 8000,
                        'mess': 5000,
                        'library': 500,
                        'sports': 300,
                        'other': 1200,
                        'total': 27000
                    },
                    'Civil Engineering': {
                        'tuition': 11000,
                        'hostel': 8000,
                        'mess': 5000,
                        'library': 500,
                        'sports': 300,
                        'other': 1200,
                        'total': 26000
                    },
                    'Business Administration': {
                        'tuition': 10000,
                        'hostel': 8000,
                        'mess': 5000,
                        'library': 500,
                        'sports': 300,
                        'other': 1200,
                        'total': 25000
                    }
                },
                'postgraduate': {
                    'MS Computer Science': {
                        'tuition': 20000,
                        'hostel': 10000,
                        'mess': 6000,
                        'library': 800,
                        'research': 1000,
                        'other': 1200,
                        'total': 39000
                    },
                    'MBA': {
                        'tuition': 25000,
                        'hostel': 10000,
                        'mess': 6000,
                        'library': 800,
                        'industry': 1200,
                        'other': 1000,
                        'total': 44000
                    },
                    'MS Mechanical': {
                        'tuition': 18000,
                        'hostel': 10000,
                        'mess': 6000,
                        'library': 800,
                        'research': 1000,
                        'other': 1200,
                        'total': 37000
                    }
                }
            },
            
            'timetable': {
                'Computer Science': {
                    'Semester 1': {
                        'Monday': [
                            {'time': '9:00-10:00', 'subject': 'Programming Fundamentals', 'room': 'CS101'},
                            {'time': '10:00-11:00', 'subject': 'Mathematics I', 'room': 'M201'},
                            {'time': '11:00-12:00', 'subject': 'Physics', 'room': 'P301'},
                            {'time': '12:00-1:00', 'subject': 'Lunch Break', 'room': 'Cafeteria'},
                            {'time': '1:00-3:00', 'subject': 'Programming Lab', 'room': 'CS Lab1'},
                            {'time': '3:00-4:00', 'subject': 'English', 'room': 'E102'}
                        ],
                        'Tuesday': [
                            {'time': '9:00-10:00', 'subject': 'Data Structures', 'room': 'CS102'},
                            {'time': '10:00-11:00', 'subject': 'Digital Logic', 'room': 'EE201'},
                            {'time': '11:00-12:00', 'subject': 'Mathematics I', 'room': 'M201'},
                            {'time': '12:00-1:00', 'subject': 'Lunch Break', 'room': 'Cafeteria'},
                            {'time': '1:00-3:00', 'subject': 'Digital Lab', 'room': 'EE Lab2'},
                            {'time': '3:00-4:00', 'subject': 'Library Study', 'room': 'Library'}
                        ],
                        'Wednesday': [
                            {'time': '9:00-10:00', 'subject': 'Computer Architecture', 'room': 'CS103'},
                            {'time': '10:00-11:00', 'subject': 'Programming Fundamentals', 'room': 'CS101'},
                            {'time': '11:00-12:00', 'subject': 'Physics', 'room': 'P301'},
                            {'time': '12:00-1:00', 'subject': 'Lunch Break', 'room': 'Cafeteria'},
                            {'time': '1:00-3:00', 'subject': 'Project Work', 'room': 'CS Lab2'},
                            {'time': '3:00-4:00', 'subject': 'Seminar', 'room': 'Seminar Hall'}
                        ],
                        'Thursday': [
                            {'time': '9:00-10:00', 'subject': 'Data Structures', 'room': 'CS102'},
                            {'time': '10:00-11:00', 'subject': 'Digital Logic', 'room': 'EE201'},
                            {'time': '11:00-12:00', 'subject': 'English', 'room': 'E102'},
                            {'time': '12:00-1:00', 'subject': 'Lunch Break', 'room': 'Cafeteria'},
                            {'time': '1:00-3:00', 'subject': 'Programming Lab', 'room': 'CS Lab1'},
                            {'time': '3:00-4:00', 'subject': 'Sports', 'room': 'Sports Complex'}
                        ],
                        'Friday': [
                            {'time': '9:00-10:00', 'subject': 'Computer Architecture', 'room': 'CS103'},
                            {'time': '10:00-11:00', 'subject': 'Mathematics I', 'room': 'M201'},
                            {'time': '11:00-12:00', 'subject': 'Review Session', 'room': 'CS101'},
                            {'time': '12:00-1:00', 'subject': 'Lunch Break', 'room': 'Cafeteria'},
                            {'time': '1:00-3:00', 'subject': 'Guest Lecture', 'room': 'Auditorium'},
                            {'time': '3:00-4:00', 'subject': 'Club Activities', 'room': 'Various'}
                        ]
                    }
                }
            },
            
            'admissions': {
                'eligibility': {
                    'undergraduate': 'Minimum 60% in 12th grade with PCM/PCB',
                    'postgraduate': 'Bachelor\'s degree with minimum 60% marks'
                },
                'entrance_exams': ['JEE Main', 'State CET', 'University Entrance Test'],
                'deadlines': {
                    'application_start': 'March 1, 2024',
                    'application_end': 'June 30, 2024',
                    'entrance_exam': 'July 15, 2024',
                    'result_declaration': 'August 1, 2024',
                    'counseling': 'August 5-20, 2024'
                },
                'required_documents': [
                    'Mark sheets of 10th and 12th',
                    'Transfer Certificate',
                    'Character Certificate',
                    'Caste Certificate (if applicable)',
                    'Passport size photographs',
                    'Aadhar Card copy'
                ]
            },
            
            'contact': {
                'phone': '+91-9876543210',
                'email': 'info@techuniversity.edu',
                'website': 'www.techuniversity.edu',
                'address': '123 University Road, Tech City, State - 12345',
                'office_hours': 'Monday-Friday: 9:00 AM - 5:00 PM',
                'departments': {
                    'Admissions': '+91-9876543211',
                    'Accounts': '+91-9876543212',
                    'Academic': '+91-9876543213',
                    'Hostel': '+91-9876543214',
                    'Library': '+91-9876543215'
                }
            },
            
            'facilities': {
                'academic': ['Smart Classrooms', 'Well-equipped Labs', 'Library with 50,000+ books', 'Computer Center'],
                'hostel': ['Separate hostels for boys and girls', 'Wi-Fi enabled rooms', '24x7 security', 'Mess facility'],
                'sports': ['Cricket Ground', 'Basketball Court', 'Tennis Court', 'Gymnasium', 'Swimming Pool'],
                'other': ['Medical Center', 'Bank ATM', 'Cafeteria', 'Transport Facility', 'Parking']
            },
            
            'courses': {
                'undergraduate': {
                    'Engineering': ['Computer Science', 'Mechanical', 'Electrical', 'Civil'],
                    'Management': ['Business Administration'],
                    'duration': '4 years',
                    'total_seats': 480
                },
                'postgraduate': {
                    'Engineering': ['MS Computer Science', 'MS Mechanical'],
                    'Management': ['MBA'],
                    'duration': '2 years',
                    'total_seats': 120
                }
            },
            
            'events': [
                {'name': 'TechFest 2024', 'date': '2024-03-15 to 2024-03-17', 'description': 'Annual technical festival'},
                {'name': 'Career Fair', 'date': '2024-04-10', 'description': 'Job opportunities with top companies'},
                {'name': 'Alumni Meet', 'date': '2024-05-05', 'description': 'Annual alumni gathering'},
                {'name': 'Sports Week', 'date': '2024-06-01 to 2024-06-07', 'description': 'Inter-college sports competition'},
                {'name': 'Cultural Fest', 'date': '2024-09-20 to 2024-09-22', 'description': 'Cultural events and competitions'}
            ]
        }
    
    def preprocess_query(self, query: str) -> str:
        """Clean and preprocess user query"""
        query = query.lower().strip()
        query = re.sub(r'[^\w\s]', '', query)
        return query
    
    def extract_keywords(self, query: str) -> List[str]:
        """Extract relevant keywords from query"""
        keywords = {
            'fee': ['fee', 'cost', 'charges', 'tuition', 'payment', 'money', 'price'],
            'timetable': ['timetable', 'schedule', 'time', 'class', 'timing', 'period'],
            'admission': ['admission', 'apply', 'application', 'entrance', 'eligibility', 'join'],
            'contact': ['contact', 'phone', 'email', 'address', 'reach', 'call'],
            'course': ['course', 'program', 'degree', 'branch', 'stream', 'department'],
            'facility': ['facility', 'infrastructure', 'lab', 'library', 'hostel', 'sports'],
            'event': ['event', 'fest', 'festival', 'competition', 'activity', 'program'],
            'college': ['college', 'university', 'campus', 'about', 'info', 'details']
        }
        
        found_categories = []
        for category, terms in keywords.items():
            if any(term in query for term in terms):
                found_categories.append(category)
        
        return found_categories
    
    def get_fee_info(self, query: str) -> str:
        """Handle fee-related queries"""
        response = "💰 **FEE STRUCTURE INFORMATION** 💰\n\n"
        
        # Check for specific course mention
        courses_mentioned = []
        for level in self.college_data['fee_structure']:
            for course in self.college_data['fee_structure'][level]:
                if course.lower() in query:
                    courses_mentioned.append((level, course))
        
        if courses_mentioned:
            for level, course in courses_mentioned:
                fee_info = self.college_data['fee_structure'][level][course]
                response += f"📚 {course} ({level.title()}):\n"
                for component, amount in fee_info.items():
                    if component != 'total':
                        response += f"   • {component.title()}: ₹{amount:,}\n"
                response += f"   • TOTAL: ₹{fee_info['total']:,}\n\n"
        else:
            # Show all fee structures
            for level in self.college_data['fee_structure']:
                response += f"📖 {level.upper()} PROGRAMS:\n"
                for course, fee_info in self.college_data['fee_structure'][level].items():
                    response += f"   • {course}: ₹{fee_info['total']:,}/year\n"
                response += "\n"
            
            response += "💡 Ask about a specific course for detailed breakdown!\n"
            response += "Example: 'Computer Science fee structure'"
        
        return response
    
    def get_timetable_info(self, query: str) -> str:
        """Handle timetable-related queries"""
        response = "📅 **TIMETABLE INFORMATION** 📅\n\n"
        
        # Check for specific course mention
        course_found = False
        for course in self.college_data['timetable']:
            if course.lower() in query:
                course_found = True
                timetable = self.college_data['timetable'][course]['Semester 1']
                response += f"🎓 {course} - Semester 1 Schedule:\n\n"
                
                for day, schedule in timetable.items():
                    response += f"📖 {day.upper()}:\n"
                    for period in schedule:
                        response += f"   {period['time']} | {period['subject']} | {period['room']}\n"
                    response += "\n"
        
        if not course_found:
            response += "Available timetables for:\n"
            for course in self.college_data['timetable']:
                response += f"   • {course}\n"
            response += "\n💡 Ask: 'Computer Science timetable' for detailed schedule"
        
        return response
    
    def get_admission_info(self, query: str) -> str:
        """Handle admission-related queries"""
        admission_info = self.college_data['admissions']
        response = "🎓 **ADMISSION INFORMATION** 🎓\n\n"
        
        response += "📋 ELIGIBILITY CRITERIA:\n"
        for level, criteria in admission_info['eligibility'].items():
            response += f"   • {level.title()}: {criteria}\n"
        
        response += "\n📝 ENTRANCE EXAMS ACCEPTED:\n"
        for exam in admission_info['entrance_exams']:
            response += f"   • {exam}\n"
        
        response += "\n📅 IMPORTANT DATES:\n"
        for event, date in admission_info['deadlines'].items():
            response += f"   • {event.replace('_', ' ').title()}: {date}\n"
        
        response += "\n📄 REQUIRED DOCUMENTS:\n"
        for doc in admission_info['required_documents']:
            response += f"   • {doc}\n"
        
        return response
    
    def get_contact_info(self, query: str) -> str:
        """Handle contact-related queries"""
        contact = self.college_data['contact']
        response = "📞 **CONTACT INFORMATION** 📞\n\n"
        
        response += f"🏢 Main Office:\n"
        response += f"   📱 Phone: {contact['phone']}\n"
        response += f"   📧 Email: {contact['email']}\n"
        response += f"   🌐 Website: {contact['website']}\n"
        response += f"   📍 Address: {contact['address']}\n"
        response += f"   🕒 Office Hours: {contact['office_hours']}\n\n"
        
        response += "🏬 Department-wise Contact:\n"
        for dept, phone in contact['departments'].items():
            response += f"   • {dept}: {phone}\n"
        
        return response
    
    def get_course_info(self, query: str) -> str:
        """Handle course-related queries"""
        courses = self.college_data['courses']
        response = "📚 **COURSES OFFERED** 📚\n\n"
        
        for level, info in courses.items():
            response += f"🎓 {level.upper()} PROGRAMS:\n"
            response += f"   Duration: {info['duration']}\n"
            response += f"   Total Seats: {info['total_seats']}\n\n"
            
            for category, course_list in info.items():
                if isinstance(course_list, list):
                    response += f"   📖 {category}:\n"
                    for course in course_list:
                        response += f"      • {course}\n"
            response += "\n"
        
        return response
    
    def get_facility_info(self, query: str) -> str:
        """Handle facility-related queries"""
        facilities = self.college_data['facilities']
        response = "🏢 **CAMPUS FACILITIES** 🏢\n\n"
        
        for category, items in facilities.items():
            response += f"📋 {category.upper()} FACILITIES:\n"
            for item in items:
                response += f"   • {item}\n"
            response += "\n"
        
        return response
    
    def get_event_info(self, query: str) -> str:
        """Handle event-related queries"""
        events = self.college_data['events']
        response = "🎉 **UPCOMING EVENTS** 🎉\n\n"
        
        for event in events:
            response += f"📅 {event['name']}\n"
            response += f"   Date: {event['date']}\n"
            response += f"   Description: {event['description']}\n\n"
        
        return response
    
    def get_college_info(self, query: str) -> str:
        """Handle general college information queries"""
        info = self.college_data['college_info']
        response = "🏛️ **ABOUT OUR COLLEGE** 🏛️\n\n"
    
    
        
        response += f"🎓 College Name: {info['name']}\n"
        response += f"📅 Established: {info['established']}\n"
        response += f"📍 Location: {info['location']}\n"
        response += f"🏢 Type: {info['type']}\n"
        response += f"⭐ Accreditation: {info['accreditation']}\n\n"
        
        response += "✨ We are committed to providing quality education and fostering innovation!"
        
        return response
    
    def get_help_info(self) -> str:
        """Provide help information"""
        response = "🤖 **HOW CAN I HELP YOU?** 🤖\n\n"
        response += "I can provide information about:\n\n"
        response += "💰 Fee Structure - Ask: 'fee structure', 'CS fees', 'MBA cost'\n"
        response += "📅 Timetables - Ask: 'timetable', 'CS schedule', 'class timings'\n"
        response += "🎓 Admissions - Ask: 'admission', 'how to apply', 'eligibility'\n"
        response += "📞 Contact Info - Ask: 'contact', 'phone number', 'address'\n"
        response += "📚 Courses - Ask: 'courses', 'programs', 'what courses'\n"
        response += "🏢 Facilities - Ask: 'facilities', 'hostel', 'library', 'labs'\n"
        response += "🎉 Events - Ask: 'events', 'fest', 'activities'\n"
        response += "🏛️ College Info - Ask: 'about college', 'college details'\n\n"
        response += "Just type your question naturally! 😊"
        
        return response
    
    def process_query(self, user_input: str) -> str:
        """Main method to process user queries"""
        if not user_input.strip():
            return "Please ask me something! Type 'help' to see what I can do. 😊"
        
        # Store conversation
        self.conversation_history.append({
            'user': user_input,
            'timestamp': datetime.datetime.now()
        })
        
        query = self.preprocess_query(user_input)
        keywords = self.extract_keywords(query)
        
        # Handle help queries
        if any(word in query for word in ['help', 'hi', 'hello', 'start']):
            return self.get_help_info()
        
        # Process based on identified keywords
        response = ""
        
        if 'fee' in keywords:
            response = self.get_fee_info(query)
        elif 'timetable' in keywords:
            response = self.get_timetable_info(query)
        elif 'admission' in keywords:
            response = self.get_admission_info(query)
        elif 'contact' in keywords:
            response = self.get_contact_info(query)
        elif 'course' in keywords:
            response = self.get_course_info(query)
        elif 'facility' in keywords:
            response = self.get_facility_info(query)
        elif 'event' in keywords:
            response = self.get_event_info(query)
        elif 'college' in keywords:
            response = self.get_college_info(query)
        else:
            # Default response with suggestions
            response = f"I understand you're asking about '{user_input}', but I'm not sure how to help with that.\n\n"
            response += "Here are some things you can ask me:\n"
            response += "• 'fee structure' or 'CS fees'\n"
            response += "• 'timetable' or 'class schedule'\n"
            response += "• 'admission process'\n"
            response += "• 'contact information'\n"
            response += "• 'available courses'\n"
            response += "• 'campus facilities'\n"
            response += "• 'upcoming events'\n\n"
            response += "Type 'help' for more options! 😊"
        
        # Store bot response
        self.conversation_history.append({
            'bot': response,
            'timestamp': datetime.datetime.now()
        })
        
        return response

# Initialize the chatbot
chatbot = CollegeChatbot()

def chat():
    """Main chat interface"""
    print("=" * 60)
    print("🎓 WELCOME TO TECH UNIVERSITY CHATBOT 🎓")
    print("=" * 60)
    print("Hi! I'm your college assistant. I can help you with:")
    print("• Fee Structure • Timetables • Admissions • Contact Info")
    print("• Courses • Facilities • Events • General Information")
    print("\nType 'quit' or 'exit' to end the conversation")
    print("Type 'help' to see all available options")
    print("-" * 60)
    
    while True:
        try:
            user_input = input("\n🔍 You: ").strip()
            
            if user_input.lower() in ['quit', 'exit', 'bye', 'goodbye']:
                print("\n👋 Thank you for using Tech University Chatbot!")
                print("Have a great day! 🌟")
                break
                
            if not user_input:
                print("🤖 Bot: Please type something! 😊")
                continue
                
            print("\n🤖 Bot:")
            print(chatbot.process_query(user_input))
            print("-" * 60)
            
        except KeyboardInterrupt:
            print("\n\n👋 Goodbye! Thanks for using the chatbot!")
            break
        except Exception as e:
            print(f"\n❌ Sorry, I encountered an error: {str(e)}")
            print("Please try again or type 'help' for assistance.")

# Example usage and testing functions
def demo_queries():
    """Demonstrate the chatbot with sample queries"""
    print("🧪 CHATBOT DEMO - Sample Queries")
    print("=" * 50)
    
    sample_queries = [
        "Hello",
        "What is the fee structure for Computer Science?",
        "Show me the timetable",
        "Admission requirements",
        "Contact information",
        "Available courses",
        "Campus facilities",
        "Upcoming events"
    ]
    
    for query in sample_queries:
        print(f"\n🔍 Query: {query}")
        print("🤖 Response:")
        print(chatbot.process_query(query))
        print("-" * 50)



if __name__ == "__main__":
    print("Choose an option:")
    print("1. Start Interactive Chat")
    print("2. Run Demo Queries")
    
    choice = input("\nEnter choice (1 or 2): ").strip()
    
    if choice == "1":
        chat()
    elif choice == "2":
        demo_queries()
    else:
        print("Invalid choice. Starting interactive chat...")
        chat()
  # Run the chatbot[Contest.ipynb](https://github.com/user-attachments/files/22637099/Contest.ipynb)
