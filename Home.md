Welcome to the hellen-s-therapy wiki!
This wiki documents the setup, design, and maintenance of the Serenity Counseling website.  

# 📌 **Quick Links:**  
- [Design System](https://github.com/leodean2/Hellen-counseling/wiki/Design-System)  
- [Deployment Guide](https://github.com/leodean2/Hellen-counseling/wiki/Deployment)  
- [Troubleshooting](https://github.com/leodean2/Hellen-counseling/wiki/Troubleshooting)  

# Design System
### **Colors**  
| Role               | Hex       | Example Usage          |  
|--------------------|-----------|------------------------|  
| Primary Blue       | `#4a6fa5` | Headers, buttons       |  
| Accent Teal        | `#4fc3f7` | Call-to-action buttons |  
| Dark Background    | `#343a40` | Footer                 |  

### **Typography**  
- **Headings:** `Segoe UI`, semi-bold  
- **Body Text:** `Tahoma, sans-serif`, 16px  

### **Spacing**  
- Base unit: `8px` (used for margins/paddings in multiples: 8px, 16px, 24px)  


# Deployment Guide
### **Netlify**  
1. Sign up/log in to [Netlify](https://www.netlify.com/).  
2. Drag-and-drop the `dist` folder **or** connect your GitHub repo.  
3. Enable **Netlify Forms** in `Settings > Forms` for the contact form.  

### **GitHub Pages**  
1. Go to `Settings > Pages`.  
2. Select `main` branch and `/docs` folder.  
3. Access your live site at `https://username.github.io/serenity-counseling`.  

# Troubleshooting
### **Form Not Submitting?**  
✅ Ensure Netlify Forms is enabled (for Netlify deployments).  
✅ Add `name` attributes to all form inputs (e.g., `<input name="email">`).  

### **Mobile Menu Not Working?**  
✅ Check if the JavaScript file is linked properly in `<head>`.  
✅ Verify the CSS `active` class is toggled (use browser DevTools). 

# # # Future Improvements
- [ ] Online booking system (Calendly integration)  
- [ ] Therapist portal (password-protected)  
- [ ] Blog section for mental health resources   
