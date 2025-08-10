<template>
  <div id="app">
    <header class="app-header">
      <h1>📋 Sumit's Task Manager</h1>
      <p>Manage your tasks efficiently</p>
    </header>

    <main class="container">
      <!-- Add Task Form -->
      <div class="task-form-section">
        <h2>{{ editingTask ? 'Edit Task' : 'Add New Task' }}</h2>
        <form @submit.prevent="editingTask ? updateTask() : addTask()" class="task-form">
          <div class="form-group">
            <label for="title">Title:</label>
            <input 
              type="text" 
              id="title"
              v-model="taskForm.title" 
              placeholder="Enter task title..."
              required
              maxlength="100"
            />
          </div>
          
          <div class="form-group">
            <label for="description">Description:</label>
            <textarea 
              id="description"
              v-model="taskForm.description" 
              placeholder="Enter task description..."
              required
              maxlength="500"
              rows="3"
            ></textarea>
          </div>
          
          <div class="form-group">
            <label for="status">Status:</label>
            <select id="status" v-model="taskForm.status">
              <option value="Pending">Pending</option>
              <option value="Completed">Completed</option>
            </select>
          </div>
          
          <div class="form-actions">
            <button type="submit" class="btn btn-primary">
              {{ editingTask ? 'Update Task' : 'Add Task' }}
            </button>
            <button 
              v-if="editingTask" 
              type="button" 
              @click="cancelEdit()" 
              class="btn btn-secondary"
            >
              Cancel
            </button>
          </div>
        </form>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="loading">
        <p>Loading tasks...</p>
      </div>

      <!-- Tasks List -->
      <div v-else class="tasks-section">
        <h2>Tasks List ({{ tasks.length }} tasks)</h2>
        
        <div v-if="tasks.length === 0" class="no-tasks">
          <p>No tasks available. Add your first task above! 🎯</p>
        </div>
        
        <div v-else class="tasks-grid">
          <div 
            v-for="task in tasks" 
            :key="task._id" 
            class="task-card"
            :class="{ 'completed': task.status === 'Completed' }"
          >
            <div class="task-header">
              <h3>{{ task.title }}</h3>
              <span class="status-badge" :class="task.status.toLowerCase()">
                {{ task.status }}
              </span>
            </div>
            
            <p class="task-description">{{ task.description }}</p>
            
            <div class="task-meta">
              <small>Created: {{ formatDate(task.createdAt) }}</small>
              <small v-if="task.updatedAt !== task.createdAt">
                Updated: {{ formatDate(task.updatedAt) }}
              </small>
            </div>
            
            <div class="task-actions">
              <button @click="editTask(task)" class="btn btn-edit">
                ✏️ Edit
              </button>
              <button @click="deleteTask(task._id)" class="btn btn-delete">
                🗑️ Delete
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Error/Success Messages -->
      <div v-if="message" class="message" :class="messageType">
        {{ message }}
      </div>
    </main>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'App',
  data() {
    return {
      // Form data
      taskForm: {
        title: '',
        description: '',
        status: 'Pending'
      },
      
      // Application state
      tasks: [],
      loading: false,
      editingTask: null,
      message: '',
      messageType: 'success', // 'success' or 'error'
      
      // API base URL - change this to your backend URL
      apiUrl: `${process.env.VUE_APP_API_URL || 'http://localhost:5000'}/api/tasks`
    };
  },
  
  // Load tasks when component is created
  created() {
    this.fetchTasks();
  },
  
  methods: {
    // Fetch all tasks from backend
    async fetchTasks() {
      try {
        this.loading = true;
        const response = await axios.get(this.apiUrl);
        
        if (response.data.success) {
          this.tasks = response.data.data;
        } else {
          this.showMessage('Failed to load tasks', 'error');
        }
      } catch (error) {
        console.error('Error fetching tasks:', error);
        this.showMessage('Error connecting to server', 'error');
      } finally {
        this.loading = false;
      }
    },
    
    // Add new task
    async addTask() {
      try {
        const response = await axios.post(this.apiUrl, this.taskForm);
        
        if (response.data.success) {
          this.tasks.unshift(response.data.data); // Add to beginning of array
          this.resetForm();
          this.showMessage('Task added successfully!', 'success');
        } else {
          this.showMessage('Failed to add task', 'error');
        }
      } catch (error) {
        console.error('Error adding task:', error);
        this.showMessage('Error adding task', 'error');
      }
    },
    
    // Update existing task
    async updateTask() {
      try {
        const response = await axios.put(
          `${this.apiUrl}/${this.editingTask._id}`, 
          this.taskForm
        );
        
        if (response.data.success) {
          // Update task in the tasks array
          const index = this.tasks.findIndex(t => t._id === this.editingTask._id);
          if (index !== -1) {
            this.tasks.splice(index, 1, response.data.data);
          }
          
          this.resetForm();
          this.editingTask = null;
          this.showMessage('Task updated successfully!', 'success');
        } else {
          this.showMessage('Failed to update task', 'error');
        }
      } catch (error) {
        console.error('Error updating task:', error);
        this.showMessage('Error updating task', 'error');
      }
    },
    
    // Delete task
    async deleteTask(taskId) {
      if (!confirm('Are you sure you want to delete this task?')) {
        return;
      }
      
      try {
        const response = await axios.delete(`${this.apiUrl}/${taskId}`);
        
        if (response.data.success) {
          this.tasks = this.tasks.filter(task => task._id !== taskId);
          this.showMessage('Task deleted successfully!', 'success');
        } else {
          this.showMessage('Failed to delete task', 'error');
        }
      } catch (error) {
        console.error('Error deleting task:', error);
        this.showMessage('Error deleting task', 'error');
      }
    },
    
    // Prepare form for editing
    editTask(task) {
      this.editingTask = task;
      this.taskForm = {
        title: task.title,
        description: task.description,
        status: task.status
      };
      
      // Scroll to top
      window.scrollTo({ top: 0, behavior: 'smooth' });
    },
    
    // Cancel editing
    cancelEdit() {
      this.editingTask = null;
      this.resetForm();
    },
    
    // Reset form to initial state
    resetForm() {
      this.taskForm = {
        title: '',
        description: '',
        status: 'Pending'
      };
    },
    
    // Show success/error messages
    showMessage(text, type) {
      this.message = text;
      this.messageType = type;
      
      // Hide message after 3 seconds
      setTimeout(() => {
        this.message = '';
      }, 3000);
    },
    
    // Format date for display
    formatDate(dateString) {
      const date = new Date(dateString);
      return date.toLocaleDateString() + ' ' + date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
    }
  }
};
</script>

<style>
/* Global Styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
  color: #333;
  background-color: #f5f7fa;
}

#app {
  min-height: 100vh;
}

/* Header */
.app-header {
  background: linear-gradient(135deg, #da81ddff 0%, #864bc2ff 100%);
  color: white;
  padding: 2rem 0;
  text-align: center;
  margin-bottom: 2rem;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.app-header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.app-header p {
  font-size: 1.1rem;
  opacity: 0.9;
}

/* Container */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

/* Task Form Section */
.task-form-section {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  margin-bottom: 2rem;
}

.task-form-section h2 {
  margin-bottom: 1.5rem;
  color: #333;
}

.task-form {
  display: grid;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: #555;
}

.form-group input,
.form-group textarea,
.form-group select {
  padding: 0.75rem;
  border: 2px solid #e1e5e9;
  border-radius: 5px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: #667eea;
}

.form-actions {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
}

/* Buttons */
.btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 5px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: 600;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.btn-secondary {
  background: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background: #5a6268;
}

.btn-edit {
  background: #28a745;
  color: white;
  padding: 0.5rem 1rem;
  font-size: 0.9rem;
}

.btn-edit:hover {
  background: #218838;
}

.btn-delete {
  background: #dc3545;
  color: white;
  padding: 0.5rem 1rem;
  font-size: 0.9rem;
}

.btn-delete:hover {
  background: #c82333;
}

/* Tasks Section */
.tasks-section {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.tasks-section h2 {
  margin-bottom: 1.5rem;
  color: #333;
}

.no-tasks {
  text-align: center;
  padding: 3rem;
  color: #666;
}

.no-tasks p {
  font-size: 1.1rem;
}

/* Tasks Grid */
.tasks-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

.task-card {
  border: 2px solid #e1e5e9;
  border-radius: 10px;
  padding: 1.5rem;
  transition: all 0.3s;
  background: white;
}

.task-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
  border-color: #667eea;
}

.task-card.completed {
  border-color: #28a745;
  background: #f8fff9;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.task-header h3 {
  color: #333;
  margin: 0;
  flex: 1;
  margin-right: 1rem;
}

.status-badge {
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
}

.status-badge.pending {
  background: #fff3cd;
  color: #856404;
}

.status-badge.completed {
  background: #d4edda;
  color: #155724;
}

.task-description {
  color: #666;
  margin-bottom: 1rem;
  line-height: 1.5;
}

.task-meta {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  margin-bottom: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e1e5e9;
}

.task-meta small {
  color: #999;
  font-size: 0.8rem;
}

.task-actions {
  display: flex;
  gap: 0.5rem;
}

/* Messages */
.message {
  position: fixed;
  top: 20px;
  right: 20px;
  padding: 1rem 1.5rem;
  border-radius: 5px;
  font-weight: 600;
  z-index: 1000;
  animation: slideIn 0.3s ease;
}

.message.success {
  background: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.message.error {
  background: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

/* Loading */
.loading {
  text-align: center;
  padding: 3rem;
  color: #666;
}

/* Responsive Design */
@media (max-width: 768px) {
  .container {
    padding: 0 0.5rem;
  }
  
  .app-header h1 {
    font-size: 2rem;
  }
  
  .task-form-section,
  .tasks-section {
    padding: 1rem;
  }
  
  .tasks-grid {
    grid-template-columns: 1fr;
  }
  
  .form-actions {
    flex-direction: column;
  }
  
  .task-actions {
    flex-direction: column;
  }
  
  .message {
    position: relative;
    top: auto;
    right: auto;
    margin: 1rem 0;
  }
}
</style>