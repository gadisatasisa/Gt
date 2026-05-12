# // ============================= // FILE: package.json // ============================= { "name": "job-opportunity-platform", "version": "1.0.0", "private": true, "scripts": { "dev": "vite", "build": "vite build", "preview": "vite preview" }, "dependencies": { "framer-motion": "latest", "lucide-react": "latest", "react": "latest", "react-dom": "latest" }, "devDependencies": { "@vitejs/plugin-react": "latest", "vite": "latest" } }

// ============================= // FILE: vite.config.js // ============================= import { defineConfig } from 'vite' import react from '@vitejs/plugin-react'

export default defineConfig({ plugins: [react()], })

// ============================= // FILE: src/main.jsx // ============================= import React from 'react' import ReactDOM from 'react-dom/client' import App from './App' import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render( <React.StrictMode> <App /> </React.StrictMode> )

// ============================= // FILE: src/index.css // ============================= body { margin: 0; font-family: Arial, sans-serif; background: #f3f4f6; }

.container { max-width: 1100px; margin: auto; padding: 20px; }

.header { background: white; padding: 30px; border-radius: 20px; text-align: center; margin-bottom: 20px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }

.search { width: 100%; padding: 15px; border-radius: 12px; border: 1px solid #ccc; margin-bottom: 20px; }

.form { background: white; padding: 20px; border-radius: 20px; margin-bottom: 20px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }

.input { width: 100%; padding: 14px; margin-bottom: 15px; border-radius: 10px; border: 1px solid #ccc; }

.button { width: 100%; padding: 15px; background: black; color: white; border: none; border-radius: 12px; cursor: pointer; font-size: 16px; }

.jobs { display: grid; gap: 20px; }

.job-card { background: white; padding: 20px; border-radius: 20px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }

.job-card h2 { margin: 0; }

.job-card p { color: #555; }

// ============================= // FILE: src/App.jsx // ============================= import { useState } from 'react' import { motion } from 'framer-motion'

export default function App() { const [jobs, setJobs] = useState([ { title: 'Journalist', company: 'Media House', location: 'Addis Ababa', description: 'Report and write news professionally.' }, { title: 'Graphic Designer', company: 'Creative Studio', location: 'Remote', description: 'Design social media and branding materials.' } ])

const [search, setSearch] = useState('')

const [form, setForm] = useState({ title: '', company: '', location: '', description: '' })

const handleChange = (e) => { setForm({ ...form, [e.target.name]: e.target.value }) }

const addJob = () => { if (!form.title || !form.company) return

setJobs([...jobs, form])

setForm({
  title: '',
  company: '',
  location: '',
  description: ''
})

}

const filteredJobs = jobs.filter( (job) => job.title.toLowerCase().includes(search.toLowerCase()) || job.company.toLowerCase().includes(search.toLowerCase()) )

return ( <div className="container"> <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }} className="header" > <h1>Job Opportunity Platform</h1> <p>Find and post professional jobs easily.</p> </motion.div>

<input
    className="search"
    placeholder="Search jobs or companies..."
    value={search}
    onChange={(e) => setSearch(e.target.value)}
  />

  <div className="form">
    <input
      className="input"
      name="title"
      placeholder="Job Title"
      value={form.title}
      onChange={handleChange}
    />

    <input
      className="input"
      name="company"
      placeholder="Company Name"
      value={form.company}
      onChange={handleChange}
    />

    <input
      className="input"
      name="location"
      placeholder="Location"
      value={form.location}
      onChange={handleChange}
    />

    <textarea
      className="input"
      rows="4"
      name="description"
      placeholder="Job Description"
      value={form.description}
      onChange={handleChange}
    />

    <button className="button" onClick={addJob}>
      Post Job
    </button>
  </div>

  <div className="jobs">
    {filteredJobs.map((job, index) => (
      <motion.div
        key={index}
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        className="job-card"
      >
        <h2>{job.title}</h2>
        <p>
          <strong>{job.company}</strong> — {job.location}
        </p>
        <p>{job.description}</p>
      </motion.div>
    ))}
  </div>
</div>

) }

// ============================= // HOW TO RUN THE PROJECT // ============================= // 1. Install Node.js // 2. Open terminal // 3. Run: // npm install // npm run dev // 4. Open browser: // http://localhost:5173

// ============================= // HOW TO DEPLOY TO VERCEL // ============================= // 1. Upload project to GitHub // 2. Login to Vercel // 3. Import GitHub repository // 4. Click Deploy

// ============================= // ANDROID APK VERSION (EXPO REACT NATIVE) // =============================

// FILE: mobile/package.json { "name": "job-app-mobile", "version": "1.0.0", "main": "node_modules/expo/AppEntry.js", "scripts": { "start": "expo start", "android": "expo start --android" }, "dependencies": { "expo": "~53.0.0", "expo-status-bar": "~2.0.0", "react": "19.0.0", "react-native": "0.79.0" }, "private": true }

// FILE: mobile/App.js import React, { useState } from 'react'; import { View, Text, TextInput, TouchableOpacity, FlatList, StyleSheet, SafeAreaView, } from 'react-native';

export default function App() { const [jobs, setJobs] = useState([ { id: '1', title: 'Journalist', company: 'Media House', location: 'Addis Ababa', }, ]);

const [title, setTitle] = useState(''); const [company, setCompany] = useState(''); const [location, setLocation] = useState('');

const addJob = () => { if (!title || !company) return;

setJobs([
  ...jobs,
  {
    id: Date.now().toString(),
    title,
    company,
    location,
  },
]);

setTitle('');
setCompany('');
setLocation('');

};

return ( <SafeAreaView style={styles.container}> <Text style={styles.header}>Job Opportunity App</Text>

<TextInput
    style={styles.input}
    placeholder="Job Title"
    value={title}
    onChangeText={setTitle}
  />

  <TextInput
    style={styles.input}
    placeholder="Company"
    value={company}
    onChangeText={setCompany}
  />

  <TextInput
    style={styles.input}
    placeholder="Location"
    value={location}
    onChangeText={setLocation}
  />

  <TouchableOpacity style={styles.button} onPress={addJob}>
    <Text style={styles.buttonText}>Post Job</Text>
  </TouchableOpacity>

  <FlatList
    data={jobs}
    keyExtractor={(item) => item.id}
    renderItem={({ item }) => (
      <View style={styles.card}>
        <Text style={styles.jobTitle}>{item.title}</Text>
        <Text>{item.company}</Text>
        <Text>{item.location}</Text>
      </View>
    )}
  />
</SafeAreaView>

); }

const styles = StyleSheet.create({ container: { flex: 1, padding: 20, backgroundColor: '#f3f4f6', }, header: { fontSize: 28, fontWeight: 'bold', marginBottom: 20, marginTop: 20, }, input: { backgroundColor: 'white', padding: 14, borderRadius: 10, marginBottom: 12, }, button: { backgroundColor: 'black', padding: 16, borderRadius: 12, alignItems: 'center', marginBottom: 20, }, buttonText: { color: 'white', fontWeight: 'bold', }, card: { backgroundColor: 'white', padding: 18, borderRadius: 14, marginBottom: 12, }, jobTitle: { fontSize: 18, fontWeight: 'bold', }, });

// ============================= // HOW TO BUILD APK // =============================

// STEP 1: // Install Node.js

// STEP 2: // Install Expo CLI // npm install -g expo-cli

// STEP 3: // Open mobile folder // npm install

// STEP 4: // Run app // npx expo start

// STEP 5: // Build APK online // npx eas build -p android --profile preview

// Expo will generate downloadable APK file.

// ============================= // RECOMMENDED TOOLS // ============================= // Android Studio // VS Code // Expo Go Android App

// ============================= // FUTURE FEATURES // ============================= // - Firebase backend // - Push notifications // - User authentication // - Apply button // - CV upload // - Company dashboard // - Dark mode // - Real-time chat
