# Task Scheduler - Personal Workflow Management App

A comprehensive task management and scheduling application built with React and TypeScript, designed to organize tasks into categories, create schedule templates, and provide intelligent auto-scheduling capabilities.

## Features

### 🏠 Central Hub Dashboard
- **Overview**: All current tasks, upcoming schedule, and key project statistics at a glance
- **Quick Stats**: Total tasks, completion rates, urgent items, and overdue tasks
- **Today's Schedule**: View tasks scheduled for the current day
- **Project Progress**: Visual progress tracking for each category/project
- **Upcoming Deadlines**: Priority-sorted upcoming deadlines with overdue warnings

### 📁 Category Management
- **Hierarchical Organization**: Main categories with optional subcategories
- **Preferred Working Times**: Set specific working hours for each category
- **Color Coding**: Visual organization with customizable colors
- **Task Distribution**: View task counts and progress per category
- **Flexible Structure**: Support for complex project hierarchies

**Pre-configured Categories:**
- **Mouthpiece Studios**: Audio production and recording projects
- **goldrecordman**: Personal music and creative projects  
- **Fabulous Freebirds**: Band-related activities and performances
- **Personal**: Personal tasks and self-care

### 📅 Calendar Views
- **Weekly View**: Detailed time-slot view with drag-and-drop scheduling
- **Monthly View**: Overview of all scheduled tasks and events
- **Drag & Drop**: Easily reschedule tasks by dragging to new time slots
- **Time Conflict Detection**: Visual indicators for scheduling conflicts
- **Quick Task Creation**: Click any time slot to create a new task

### 📋 Task Management
- **Comprehensive Task Properties**:
  - Title, description, and category assignment
  - Priority levels (urgent, high, medium, low)
  - Estimated duration and deadlines
  - Status tracking (pending, in progress, completed)
  - Custom tags for additional organization
- **Smart Scheduling**: Manual or automatic time slot assignment
- **Progress Tracking**: Visual progress indicators and completion tracking
- **Flexible Workflow**: Supports both structured and ad-hoc task management

### 🎯 Schedule Templates
- **Reusable Patterns**: Create templates for recurring schedule patterns
- **Time Block System**: Define multiple time blocks per template
- **Day Selection**: Specify which days each time block applies to
- **Category Association**: Link templates to specific project categories
- **Default Templates**: Set preferred templates for automatic application

**Sample Templates:**
- **Standard Work Week**: Regular weekday schedule for studio work
- **Grandma Days**: Dedicated time blocks for family visits
- **Creative Block**: Extended periods for creative work and songwriting

### 🤖 Auto-Scheduling
- **AI-Assisted Scheduling**: Intelligent task assignment based on multiple factors
- **Priority-Based**: Respects task priorities and deadlines
- **Working Hours**: Considers preferred working times per category
- **Conflict Avoidance**: Prevents double-booking and scheduling conflicts
- **Customizable Options**:
  - Date range selection
  - Break time between tasks
  - Maximum hours per day
  - Respect for existing schedule
- **Manual Override**: All auto-scheduled items can be manually adjusted

### 🎨 Customization & Filtering
- **Color Coding**: Visual organization with customizable category colors
- **Advanced Search**: Full-text search across task titles and descriptions
- **Multi-Filter Support**:
  - Filter by categories, status, and priority
  - Date range filtering
  - Tag-based filtering
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Theme Support**: Light theme with modern, clean interface

## Technical Implementation

### Architecture
- **Frontend**: React 18 with TypeScript
- **State Management**: React Context API with useReducer
- **Styling**: Tailwind CSS for responsive design
- **Drag & Drop**: @dnd-kit for smooth drag-and-drop interactions
- **Icons**: Lucide React for consistent iconography
- **Date Handling**: date-fns for robust date manipulation
- **Data Persistence**: Local Storage with automatic backup

### Key Components
- **Dashboard**: Central hub with statistics and overview
- **Categories**: Hierarchical project organization
- **Calendar**: Weekly/monthly views with scheduling
- **Templates**: Reusable schedule pattern management
- **TaskForm**: Comprehensive task creation and editing
- **AutoScheduler**: Intelligent scheduling algorithm

### Data Models
- **Task**: Core task entity with scheduling and metadata
- **Category**: Project organization with working time preferences
- **ScheduleTemplate**: Reusable time block patterns
- **CalendarEvent**: Scheduled time slots and appointments
- **UserPreferences**: Application settings and defaults

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   cd task-scheduler
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

### Sample Data
The application comes pre-loaded with sample data including:
- Example categories for different types of work
- Sample tasks with various priorities and statuses
- Pre-configured schedule templates
- Realistic deadlines and time estimates

## Usage Guide

### Getting Started
1. **Explore the Dashboard**: Start by reviewing the overview of your tasks and projects
2. **Review Categories**: Check the pre-configured categories or create your own
3. **Add Tasks**: Create tasks and assign them to appropriate categories
4. **Schedule Work**: Use the calendar view to schedule tasks manually or try auto-scheduling
5. **Create Templates**: Build reusable schedule patterns for your regular workflow

### Best Practices
- **Set Realistic Durations**: Accurate time estimates improve scheduling quality
- **Use Priorities Wisely**: Reserve "urgent" for truly time-sensitive tasks
- **Regular Review**: Check the dashboard daily for upcoming deadlines
- **Template Utilization**: Create templates for recurring schedule patterns
- **Category Organization**: Use subcategories for complex projects

### Auto-Scheduling Tips
- Set preferred working times for each category
- Ensure tasks have realistic duration estimates
- Use priority levels to guide scheduling decisions
- Leave buffer time between tasks for transitions
- Review and adjust auto-scheduled items as needed

## Advanced Features

### Template System
Create sophisticated schedule patterns with multiple time blocks:
- Morning creative sessions (9:00-12:00, Mon-Fri)
- Afternoon meetings (14:00-16:00, Tue-Thu)
- Evening practice (19:00-21:00, Mon/Wed/Fri)

### Workflow Integration
- **Recurring Patterns**: Use templates for consistent scheduling
- **Project Phases**: Organize large projects with subcategories
- **Deadline Management**: Automatic prioritization based on due dates
- **Progress Tracking**: Visual indicators for project completion

### Data Export
- Export task lists and schedules (feature in development)
- Integration with external calendar systems (roadmap item)
- Backup and restore functionality through local storage

## Development

### Project Structure
```
src/
├── components/          # React components
├── context/            # State management
├── types/              # TypeScript interfaces
├── utils/              # Utility functions
└── index.tsx           # Application entry point
```

### Key Technologies
- **React**: Component-based UI framework
- **TypeScript**: Type-safe JavaScript
- **Tailwind CSS**: Utility-first CSS framework
- **@dnd-kit**: Modern drag-and-drop library
- **date-fns**: Modern date utility library

### Contributing
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Future Enhancements

### Planned Features
- **Calendar Integration**: Sync with Google Calendar, Apple Calendar
- **Recurring Tasks**: Automated task creation for repeating items
- **Team Collaboration**: Share categories and schedules
- **Mobile App**: Native mobile applications
- **Advanced Analytics**: Detailed productivity insights
- **Time Tracking**: Actual vs. estimated time tracking
- **Notification System**: Deadline and schedule reminders

### Roadmap
- **Phase 1**: Core functionality (✅ Complete)
- **Phase 2**: Advanced scheduling and templates (✅ Complete)
- **Phase 3**: Integration and export features (🚧 In Progress)
- **Phase 4**: Mobile support and collaboration
- **Phase 5**: Analytics and insights

## License

This project is available for personal and educational use. See the LICENSE file for details.

## Support

For questions, suggestions, or issues:
- Create an issue in the repository
- Review the documentation
- Check the sample data for usage examples

---

**Built with ❤️ for creative professionals and productivity enthusiasts**