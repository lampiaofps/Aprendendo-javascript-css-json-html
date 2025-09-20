



<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Irecê English - Dashboard Interativo</title>
    <link rel="icon" href="https://lumi.new/lumi.ing/logo.png" />
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #7c3aed;
            --primary-light: #8b5cf6;
            --primary-dark: #6d28d9;
            --secondary: #a78bfa;
            --accent: #f0abfc;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --light: #f8fafc;
            --dark: #1e293b;
            --gray: #64748b;
            --gray-light: #e2e8f0;
            --radius: 12px;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
            
            /* Theme variables */
            --bg-primary: #f5f7fa;
            --bg-secondary: #ffffff;
            --text-primary: #1e293b;
            --text-secondary: #64748b;
            --card-bg: #ffffff;

            /* Admin Theme */
            --admin-bg-primary: #0f172a;
            --admin-bg-secondary: #1e293b;
            --admin-accent: #00d4ff;
            --admin-text: #e2e8f0;
            --admin-text-secondary: #94a3b8;
        }

        .dark-mode {
            --bg-primary: #0f172a;
            --bg-secondary: #1e293b;
            --text-primary: #f1f5f9;
            --text-secondary: #94a3b8;
            --card-bg: #1e293b;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text-primary);
            background: var(--bg-primary);
            transition: var(--transition);
        }

        /* Welcome Screen Styles */
        .welcome-screen {
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
            position: relative;
            overflow: hidden;
        }

        .welcome-screen::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="20" cy="20" r="2" fill="rgba(255,255,255,0.1)"/><circle cx="80" cy="40" r="1" fill="rgba(255,255,255,0.1)"/><circle cx="40" cy="80" r="1.5" fill="rgba(255,255,255,0.1)"/></svg>');
            animation: float 20s infinite linear;
        }

        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); }
            100% { transform: translateY(-100vh) rotate(360deg); }
        }

        .welcome-content {
            position: relative;
            z-index: 2;
            max-width: 800px;
            padding: 2rem;
        }

        .welcome-logo {
            font-size: 5rem;
            margin-bottom: 1rem;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 20%, 53%, 80%, 100% {
                transform: translate3d(0,0,0);
            }
            40%, 43% {
                transform: translate3d(0, -20px, 0);
            }
            70% {
                transform: translate3d(0, -10px, 0);
            }
            90% {
                transform: translate3d(0, -4px, 0);
            }
        }

        .welcome-title {
            font-size: 4rem;
            font-weight: 700;
            margin-bottom: 1rem;
            text-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
        }

        .welcome-subtitle {
            font-size: 1.5rem;
            margin-bottom: 3rem;
            opacity: 0.9;
        }

        .welcome-buttons {
            display: flex;
            gap: 2rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .welcome-btn {
            padding: 1.5rem 3rem;
            border: none;
            border-radius: 15px;
            font-size: 1.25rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 1rem;
            min-width: 250px;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        .welcome-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transition: left 0.5s;
        }

        .welcome-btn:hover::before {
            left: 100%;
        }

        .welcome-btn.student {
            background: linear-gradient(135deg, #10b981 0%, #047857 100%);
            color: white;
            box-shadow: 0 8px 30px rgba(16, 185, 129, 0.3);
        }

        .welcome-btn.admin {
            background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
            color: white;
            box-shadow: 0 8px 30px rgba(239, 68, 68, 0.3);
        }

        .welcome-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.2);
        }

        /* Student Dashboard Styles */
        .student-dashboard {
            min-height: 100vh;
            background: var(--bg-primary);
        }

        /* Header Styles */
        .header {
            background: linear-gradient(135deg, #7c3aed 0%, #6d28d9 100%);
            color: white;
            padding: 1rem 0;
            box-shadow: var(--shadow-lg);
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .logo-icon {
            width: 2rem;
            height: 2rem;
            background: white;
            border-radius: 0.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.25rem;
        }

        .logo-text h1 {
            font-size: 1.5rem;
            font-weight: 700;
        }

        .logo-text p {
            font-size: 0.75rem;
            color: rgba(255, 255, 255, 0.8);
        }

        .nav-links {
            display: flex;
            gap: 1.5rem;
            list-style: none;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            padding: 0.5rem 1rem;
            border-radius: 0.5rem;
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-links a:hover,
        .nav-links a.active {
            background: rgba(255, 255, 255, 0.2);
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .stats {
            display: flex;
            gap: 1rem;
            font-size: 0.875rem;
        }

        .stat-item {
            display: flex;
            align-items: center;
            gap: 0.25rem;
        }

        .user-profile {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .user-avatar {
            width: 2rem;
            height: 2rem;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Layout */
        .layout {
            display: flex;
            min-height: calc(100vh - 80px);
        }

        /* Sidebar */
        .sidebar {
            width: 16rem;
            background: var(--card-bg);
            box-shadow: var(--shadow);
            padding: 1.5rem;
        }

        .sidebar-section {
            margin-bottom: 2rem;
        }

        .sidebar-title {
            font-size: 0.75rem;
            font-weight: 600;
            color: var(--gray);
            text-transform: uppercase;
            letter-spacing: 0.05em;
            margin-bottom: 0.75rem;
        }

        .sidebar-menu {
            list-style: none;
        }

        .sidebar-menu li {
            margin-bottom: 0.5rem;
        }

        .sidebar-menu a {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            padding: 0.75rem;
            color: var(--text-secondary);
            text-decoration: none;
            border-radius: 0.5rem;
            transition: var(--transition);
        }

        .sidebar-menu a:hover,
        .sidebar-menu a.active {
            background: var(--primary);
            color: white;
        }

        .progress-card {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 1rem;
            border-radius: var(--radius);
            margin-top: 1rem;
        }

        .progress-bar {
            width: 100%;
            height: 0.5rem;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 0.25rem;
            margin-top: 0.5rem;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: white;
            border-radius: 0.25rem;
            width: 85%;
            transition: var(--transition);
        }

        /* Main Content */
        .main-content {
            flex: 1;
            padding: 2rem;
            overflow-y: auto;
        }

        /* Cards */
        .card {
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            padding: 1.5rem;
            margin-bottom: 1.5rem;
            transition: var(--transition);
        }

        .card:hover {
            box-shadow: var(--shadow-lg);
            transform: translateY(-2px);
        }

        /* Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-bottom: 2rem;
        }

        .stat-card {
            background: var(--card-bg);
            padding: 1.5rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            display: flex;
            align-items: center;
            justify-content: space-between;
            transition: var(--transition);
        }

        .stat-card:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-lg);
        }

        .stat-card.blue {
            background: linear-gradient(135deg, #3b82f6 0%, #1d4ed8 100%);
            color: white;
        }

        .stat-card.green {
            background: linear-gradient(135deg, #10b981 0%, #047857 100%);
            color: white;
        }

        .stat-card.purple {
            background: linear-gradient(135deg, #8b5cf6 0%, #7c3aed 100%);
            color: white;
        }

        .stat-card.pink {
            background: linear-gradient(135deg, #ec4899 0%, #be185d 100%);
            color: white;
        }

        .stat-card.orange {
            background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
            color: white;
        }

        .stat-info h3 {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 0.25rem;
        }

        .stat-info p {
            font-size: 0.875rem;
            opacity: 0.9;
        }

        .stat-icon {
            font-size: 2.5rem;
            opacity: 0.8;
        }

        /* Flashcards */
        .flashcards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .flashcard {
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            overflow: hidden;
            transition: var(--transition);
            position: relative;
        }

        .flashcard:hover {
            transform: translateY(-5px) scale(1.02);
            box-shadow: var(--shadow-lg);
        }

        .flashcard-image {
            width: 100%;
            height: 12rem;
            object-fit: cover;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            position: relative;
        }

        .flashcard-badges {
            position: absolute;
            top: 0.5rem;
            left: 0.5rem;
            right: 0.5rem;
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
        }

        .badge {
            padding: 0.25rem 0.75rem;
            border-radius: 1rem;
            font-size: 0.75rem;
            font-weight: 600;
            color: white;
        }

        .badge.success {
            background: var(--success);
        }

        .badge.primary {
            background: var(--primary);
        }

        .flashcard-actions {
            display: flex;
            gap: 0.25rem;
        }

        .action-btn {
            width: 2rem;
            height: 2rem;
            border: none;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.9);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
        }

        .action-btn:hover {
            background: white;
            transform: scale(1.1);
        }

        .flashcard-content {
            padding: 1rem;
            text-align: center;
        }

        .flashcard-word {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-primary);
            margin-bottom: 0.25rem;
        }

        .flashcard-pronunciation {
            color: var(--primary);
            font-weight: 500;
            margin-bottom: 0.25rem;
        }

        .flashcard-translation {
            color: var(--text-secondary);
            font-style: italic;
            margin-bottom: 1rem;
        }

        .flashcard-controls {
            display: flex;
            gap: 0.5rem;
        }

        .btn {
            flex: 1;
            padding: 0.75rem;
            border: none;
            border-radius: 0.5rem;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
        }

        .btn-primary:hover {
            background: var(--primary-dark);
        }

        .btn-danger {
            background: var(--danger);
            color: white;
        }

        .btn-danger:hover {
            background: #dc2626;
        }

        /* Filters */
        .filters {
            display: flex;
            gap: 1rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
            align-items: center;
        }

        .filter-select {
            padding: 0.75rem;
            border: 2px solid var(--gray-light);
            border-radius: 0.5rem;
            background: var(--card-bg);
            color: var(--text-primary);
            font-size: 0.875rem;
            min-width: 150px;
        }

        .filter-select:focus {
            outline: none;
            border-color: var(--primary);
        }

        .filter-btn {
            padding: 0.75rem 1rem;
            border: 2px solid var(--gray-light);
            border-radius: 0.5rem;
            background: var(--card-bg);
            color: var(--text-secondary);
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .filter-btn.active,
        .filter-btn:hover {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }

        .add-btn {
            margin-left: auto;
            background: var(--success);
            color: white;
            border: none;
        }

        .add-btn:hover {
            background: #059669;
        }

        /* Phrases */
        .phrases-section {
            margin-bottom: 2rem;
        }

        .section-title {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            margin-bottom: 1.5rem;
        }

        .section-icon {
            width: 2rem;
            height: 2rem;
            background: var(--success);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
        }

        .phrases-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 1.5rem;
        }

        .phrase-card {
            background: var(--card-bg);
            padding: 1.5rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .phrase-card:hover {
            box-shadow: var(--shadow-lg);
            transform: translateY(-2px);
        }

        .phrase-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 1rem;
        }

        .difficulty-badge {
            padding: 0.25rem 0.75rem;
            border-radius: 1rem;
            font-size: 0.75rem;
            font-weight: 600;
        }

        .difficulty-badge.easy {
            background: rgba(16, 185, 129, 0.1);
            color: #065f46;
        }

        .difficulty-badge.medium {
            background: rgba(245, 158, 11, 0.1);
            color: #92400e;
        }

        .difficulty-badge.hard {
            background: rgba(239, 68, 68, 0.1);
            color: #991b1b;
        }

        .phrase-actions {
            display: flex;
            gap: 0.5rem;
        }

        .phrase-english {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--text-primary);
            margin-bottom: 0.5rem;
        }

        .phrase-translation {
            color: var(--text-secondary);
            font-style: italic;
            margin-bottom: 1rem;
        }

        /* Reading */
        .reading-text {
            background: var(--card-bg);
            padding: 1.5rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            margin-bottom: 1.5rem;
        }

        .reading-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 1rem;
        }

        .reading-title {
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .reading-title h3 {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-primary);
        }

        .level-badge {
            padding: 0.25rem 0.75rem;
            border-radius: 1rem;
            font-size: 0.75rem;
            font-weight: 600;
        }

        .level-badge.beginner {
            background: rgba(16, 185, 129, 0.1);
            color: #065f46;
        }

        .level-badge.intermediate {
            background: rgba(245, 158, 11, 0.1);
            color: #92400e;
        }

        .level-badge.advanced {
            background: rgba(239, 68, 68, 0.1);
            color: #991b1b;
        }

        .reading-content {
            margin-bottom: 1rem;
        }

        .reading-content h4 {
            font-weight: 600;
            color: var(--text-secondary);
            margin-bottom: 0.5rem;
        }

        .reading-text-content {
            color: var(--text-primary);
            line-height: 1.7;
            margin-bottom: 1rem;
        }

        .reading-controls {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1rem;
            flex-wrap: wrap;
        }

        .translation-section {
            background: rgba(124, 58, 237, 0.05);
            padding: 1rem;
            border-radius: 0.5rem;
            border-left: 4px solid var(--primary);
        }

        .translation-section h4 {
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .translation-text {
            color: var(--text-secondary);
            font-style: italic;
            line-height: 1.7;
        }

        /* Quick Actions */
        .quick-actions {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-bottom: 2rem;
        }

        .quick-action {
            background: var(--card-bg);
            padding: 2rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            text-align: center;
            cursor: pointer;
            transition: var(--transition);
            text-decoration: none;
            color: inherit;
        }

        .quick-action:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-lg);
        }

        .quick-action.blue {
            background: linear-gradient(135deg, #3b82f6 0%, #1d4ed8 100%);
            color: white;
        }

        .quick-action.green {
            background: linear-gradient(135deg, #10b981 0%, #047857 100%);
            color: white;
        }

        .quick-action.orange {
            background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
            color: white;
        }

        .quick-action.purple {
            background: linear-gradient(135deg, #8b5cf6 0%, #7c3aed 100%);
            color: white;
        }

        .quick-action.red {
            background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
            color: white;
        }

        .quick-action-icon {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .quick-action-title {
            font-size: 1.25rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }

        .quick-action-description {
            opacity: 0.9;
        }

        /* Verbos Section Styles */
        .verbos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 1.5rem;
        }

        .verbo-card {
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            overflow: hidden;
            transition: var(--transition);
        }

        .verbo-card:hover {
            transform: translateY(-3px);
            box-shadow: var(--shadow-lg);
        }

        .verbo-header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .verbo-main {
            font-size: 1.5rem;
            font-weight: 700;
        }

        .verbo-translation {
            font-size: 1rem;
            opacity: 0.9;
        }

        .verbo-actions {
            display: flex;
            gap: 0.5rem;
        }

        .verbo-content {
            padding: 1.5rem;
        }

        .conjugation-section {
            margin-bottom: 1.5rem;
        }

        .conjugation-title {
            font-weight: 600;
            color: var(--text-primary);
            margin-bottom: 0.75rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .conjugation-list {
            display: grid;
            gap: 0.5rem;
        }

        .conjugation-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.5rem;
            background: rgba(124, 58, 237, 0.05);
            border-radius: 0.5rem;
            transition: var(--transition);
        }

        .conjugation-item:hover {
            background: rgba(124, 58, 237, 0.1);
        }

        .conjugation-english {
            font-weight: 500;
            color: var(--text-primary);
        }

        .conjugation-portuguese {
            color: var(--text-secondary);
            font-style: italic;
        }

        .play-conjugation-btn {
            background: none;
            border: none;
            color: var(--primary);
            cursor: pointer;
            font-size: 1rem;
            transition: var(--transition);
        }

        .play-conjugation-btn:hover {
            color: var(--primary-dark);
            transform: scale(1.1);
        }

        .verbo-controls {
            display: flex;
            gap: 0.5rem;
            margin-top: 1rem;
        }

        .btn-favorite {
            background: var(--warning);
            color: white;
        }

        .btn-favorite:hover {
            background: #d97706;
        }

        .btn-save {
            background: var(--success);
            color: white;
        }

        .btn-save:hover {
            background: #059669;
        }

        /* Add Verb Modal */
        .verb-form-group {
            margin-bottom: 1rem;
        }

        .verb-form-label {
            display: block;
            font-weight: 500;
            color: var(--text-primary);
            margin-bottom: 0.5rem;
        }

        .verb-form-input {
            width: 100%;
            padding: 0.75rem;
            border: 2px solid var(--gray-light);
            border-radius: 0.5rem;
            background: var(--card-bg);
            color: var(--text-primary);
            font-size: 1rem;
            transition: var(--transition);
        }

        .verb-form-input:focus {
            outline: none;
            border-color: var(--primary);
        }

        .verb-form-textarea {
            min-height: 100px;
            resize: vertical;
        }

        .conjugation-inputs {
            display: grid;
            gap: 0.5rem;
        }

        .conjugation-input-group {
            display: flex;
            gap: 0.5rem;
            align-items: center;
        }

        .conjugation-input-group input {
            flex: 1;
        }

        .conjugation-input-group span {
            font-size: 0.875rem;
            color: var(--text-secondary);
            min-width: 20px;
            text-align: center;
        }

        /* Admin Panel Styles */
        .admin-panel {
            background: linear-gradient(135deg, var(--admin-bg-primary) 0%, var(--admin-bg-secondary) 100%);
            min-height: 100vh;
            display: flex;
            color: var(--admin-text);
        }

        .admin-sidebar {
            width: 280px;
            background: linear-gradient(180deg, var(--admin-bg-secondary) 0%, #334155 100%);
            border-right: 2px solid var(--admin-accent);
            box-shadow: 4px 0 20px rgba(0, 212, 255, 0.1);
            padding: 20px 0;
        }

        .admin-header {
            padding: 0 20px 30px;
            border-bottom: 1px solid #334155;
            margin-bottom: 20px;
        }

        .admin-title {
            font-size: 24px;
            font-weight: 700;
            color: var(--admin-accent);
            text-shadow: 0 0 10px rgba(0, 212, 255, 0.3);
            margin-bottom: 10px;
        }

        .admin-subtitle {
            font-size: 14px;
            color: var(--admin-text-secondary);
        }

        .admin-menu {
            list-style: none;
            padding: 0 10px;
        }

        .admin-menu li {
            margin-bottom: 8px;
        }

        .admin-menu a {
            display: flex;
            align-items: center;
            padding: 15px 20px;
            color: var(--admin-text);
            text-decoration: none;
            border-radius: 12px;
            transition: all 0.3s ease;
            font-weight: 500;
            position: relative;
            overflow: hidden;
        }

        .admin-menu a:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.1), transparent);
            transition: left 0.5s;
        }

        .admin-menu a:hover:before {
            left: 100%;
        }

        .admin-menu a:hover,
        .admin-menu a.active {
            background: linear-gradient(135deg, rgba(0, 212, 255, 0.2) 0%, rgba(0, 212, 255, 0.1) 100%);
            border-left: 4px solid var(--admin-accent);
            color: var(--admin-accent);
            transform: translateX(5px);
            box-shadow: 0 4px 20px rgba(0, 212, 255, 0.2);
        }

        .admin-menu i {
            margin-right: 12px;
            font-size: 16px;
            width: 20px;
            text-align: center;
        }

        .admin-main {
            flex: 1;
            padding: 20px 30px;
            background: linear-gradient(135deg, var(--admin-bg-primary) 0%, var(--admin-bg-secondary) 100%);
        }

        .admin-top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            padding: 20px;
            background: linear-gradient(135deg, var(--admin-bg-secondary) 0%, #334155 100%);
            border-radius: 15px;
            border: 1px solid #334155;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
        }

        .admin-page-title {
            font-size: 28px;
            font-weight: 700;
            color: var(--admin-accent);
            text-shadow: 0 0 10px rgba(0, 212, 255, 0.3);
        }

        .admin-actions {
            display: flex;
            gap: 15px;
        }

        .admin-btn {
            padding: 12px 20px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            font-size: 14px;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
            position: relative;
            overflow: hidden;
        }

        .admin-btn:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            transition: left 0.5s;
        }

        .admin-btn:hover:before {
            left: 100%;
        }

        .admin-btn.primary {
            background: linear-gradient(135deg, var(--admin-accent) 0%, #0ea5e9 100%);
            color: var(--admin-bg-primary);
            box-shadow: 0 4px 15px rgba(0, 212, 255, 0.3);
        }

        .admin-btn.primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 25px rgba(0, 212, 255, 0.4);
        }

        .admin-btn.secondary {
            background: linear-gradient(135deg, #64748b 0%, #475569 100%);
            color: var(--admin-text);
            box-shadow: 0 4px 15px rgba(100, 116, 139, 0.3);
        }

        .admin-btn.secondary:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 25px rgba(100, 116, 139, 0.4);
        }

        .admin-btn.danger {
            background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
            color: white;
            box-shadow: 0 4px 15px rgba(239, 68, 68, 0.3);
        }

        .admin-btn.danger:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 25px rgba(239, 68, 68, 0.4);
        }

        .admin-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .admin-stat-card {
            background: linear-gradient(135deg, var(--admin-bg-secondary) 0%, #334155 100%);
            padding: 25px;
            border-radius: 15px;
            border: 1px solid #334155;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .admin-stat-card:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, var(--admin-accent), #0ea5e9);
        }

        .admin-stat-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 30px rgba(0, 212, 255, 0.2);
        }

        .admin-stat-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .admin-stat-title {
            font-size: 14px;
            color: var(--admin-text-secondary);
            font-weight: 500;
        }

        .admin-stat-icon {
            width: 40px;
            height: 40px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, rgba(0, 212, 255, 0.2) 0%, rgba(0, 212, 255, 0.1) 100%);
            color: var(--admin-accent);
            font-size: 18px;
        }

        .admin-stat-value {
            font-size: 32px;
            font-weight: 700;
            color: var(--admin-accent);
            text-shadow: 0 0 10px rgba(0, 212, 255, 0.3);
            margin-bottom: 5px;
        }

        .admin-stat-change {
            font-size: 12px;
            color: #10b981;
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .admin-table {
            background: linear-gradient(135deg, var(--admin-bg-secondary) 0%, #334155 100%);
            border-radius: 15px;
            overflow: hidden;
            border: 1px solid #334155;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
        }

        .admin-table-header {
            background: linear-gradient(135deg, #334155 0%, #475569 100%);
            padding: 20px;
            border-bottom: 1px solid #475569;
        }

        .admin-table-title {
            font-size: 20px;
            font-weight: 600;
            color: var(--admin-accent);
        }

        .admin-table-content {
            overflow-x: auto;
        }

        .admin-table table {
            width: 100%;
            border-collapse: collapse;
        }

        .admin-table th, 
        .admin-table td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid #334155;
        }

        .admin-table th {
            background: linear-gradient(135deg, #334155 0%, #475569 100%);
            color: var(--admin-accent);
            font-weight: 600;
            font-size: 14px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .admin-table tr:hover {
            background: rgba(0, 212, 255, 0.05);
        }

        .status-indicator {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
        }

        .status-active {
            background: rgba(16, 185, 129, 0.2);
            color: #10b981;
            border: 1px solid #10b981;
        }

        .status-inactive {
            background: rgba(239, 68, 68, 0.2);
            color: #ef4444;
            border: 1px solid #ef4444;
        }

        .payment-status {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            font-size: 12px;
            font-weight: 600;
        }

        .payment-ok {
            color: #10b981;
        }

        .payment-overdue {
            color: #ef4444;
        }

        .action-buttons {
            display: flex;
            gap: 8px;
        }

        .btn-small {
            padding: 6px 12px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 12px;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .btn-block {
            background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
            color: white;
        }

        .btn-unblock {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
            color: white;
        }

        .btn-small:hover {
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
        }

        .admin-footer {
            margin-top: 40px;
            padding: 20px;
            background: linear-gradient(135deg, var(--admin-bg-secondary) 0%, #334155 100%);
            border-radius: 15px;
            border: 1px solid #334155;
            text-align: center;
            color: var(--admin-text-secondary);
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
        }

        /* Modals */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            padding: 1rem;
        }

        .modal-content {
            background: var(--card-bg);
            border-radius: var(--radius);
            padding: 2rem;
            width: 100%;
            max-width: 500px;
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-header {
            text-align: center;
            margin-bottom: 1.5rem;
        }

        .modal-icon {
            width: 4rem;
            height: 4rem;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1rem;
            font-size: 2rem;
        }

        .modal-title {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-primary);
            margin-bottom: 0.5rem;
        }

        .modal-description {
            color: var(--text-secondary);
        }

        .form-group {
            margin-bottom: 1rem;
        }

        .form-label {
            display: block;
            font-weight: 500;
            color: var(--text-primary);
            margin-bottom: 0.5rem;
        }

        .form-input {
            width: 100%;
            padding: 0.75rem;
            border: 2px solid var(--gray-light);
            border-radius: 0.5rem;
            background: var(--card-bg);
            color: var(--text-primary);
            font-size: 1rem;
            transition: var(--transition);
        }

        .form-input:focus {
            outline: none;
            border-color: var(--primary);
        }

        .form-textarea {
            min-height: 120px;
            resize: vertical;
        }

        .modal-actions {
            display: flex;
            gap: 0.75rem;
            margin-top: 1.5rem;
        }

        .btn-secondary {
            background: transparent;
            color: var(--text-secondary);
            border: 2px solid var(--gray-light);
        }

        .btn-secondary:hover {
            background: var(--gray-light);
        }

        /* Admin Modal Styles */
        .admin-modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.8);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }

        .admin-modal-content {
            background: linear-gradient(135deg, var(--admin-bg-secondary) 0%, #334155 100%);
            padding: 40px;
            border-radius: 20px;
            border: 1px solid #334155;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
            width: 90%;
            max-width: 400px;
            color: var(--admin-text);
        }

        .admin-modal h2 {
            color: var(--admin-accent);
            margin-bottom: 20px;
            text-align: center;
            font-size: 24px;
        }

        .admin-modal .form-group {
            margin-bottom: 20px;
        }

        .admin-modal .form-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--admin-text);
            font-weight: 500;
        }

        .admin-modal .form-group input {
            width: 100%;
            padding: 12px 16px;
            border: 1px solid #334155;
            border-radius: 10px;
            background: var(--admin-bg-primary);
            color: var(--admin-text);
            font-size: 14px;
            transition: all 0.3s ease;
        }

        .admin-modal .form-group input:focus {
            outline: none;
            border-color: var(--admin-accent);
            box-shadow: 0 0 0 3px rgba(0, 212, 255, 0.1);
        }

        .admin-modal-buttons {
            display: flex;
            gap: 15px;
            margin-top: 30px;
        }

        .admin-modal-buttons button {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .btn-login {
            background: linear-gradient(135deg, var(--admin-accent) 0%, #0ea5e9 100%);
            color: var(--admin-bg-primary);
        }

        .btn-cancel {
            background: linear-gradient(135deg, #64748b 0%, #475569 100%);
            color: var(--admin-text);
        }

        /* Theme Toggle */
        .theme-toggle {
            position: fixed;
            bottom: 1.5rem;
            right: 1.5rem;
            width: 3.5rem;
            height: 3.5rem;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 50%;
            box-shadow: var(--shadow-lg);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.25rem;
            transition: var(--transition);
            z-index: 100;
        }

        .theme-toggle:hover {
            background: var(--primary-dark);
            transform: scale(1.1);
        }

        /* Toast Notifications */
        .toast {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            background: var(--card-bg);
            color: var(--text-primary);
            padding: 1rem 1.5rem;
            border-radius: 0.5rem;
            box-shadow: var(--shadow-lg);
            border-left: 4px solid var(--success);
            z-index: 1001;
            transform: translateX(100%);
            transition: transform 0.3s ease;
        }

        .toast.show {
            transform: translateX(0);
        }

        .toast.error {
            border-left-color: var(--danger);
        }

        .toast.warning {
            border-left-color: var(--warning);
        }

        /* Hidden class */
        .hidden {
            display: none !important;
        }

        /* Loading */
        .loading {
            display: inline-block;
            width: 1rem;
            height: 1rem;
            border: 2px solid rgba(255, 255, 255, 0.3);
            border-radius: 50%;
            border-top-color: currentColor;
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .welcome-title {
                font-size: 2.5rem;
            }

            .welcome-subtitle {
                font-size: 1.25rem;
            }

            .welcome-buttons {
                flex-direction: column;
                align-items: center;
            }

            .header-content {
                flex-direction: column;
                gap: 1rem;
            }

            .nav-links {
                flex-wrap: wrap;
                justify-content: center;
            }

            .layout {
                flex-direction: column;
            }

            .sidebar {
                width: 100%;
                order: 2;
            }

            .main-content {
                order: 1;
            }

            .stats-grid {
                grid-template-columns: 1fr;
            }

            .flashcards-grid {
                grid-template-columns: 1fr;
            }

            .phrases-grid {
                grid-template-columns: 1fr;
            }

            .verbos-grid {
                grid-template-columns: 1fr;
            }

            .filters {
                flex-direction: column;
                align-items: stretch;
            }

            .filter-select,
            .filter-btn {
                width: 100%;
            }

            .modal-content {
                margin: 1rem;
                width: calc(100% - 2rem);
            }

            .quick-actions {
                grid-template-columns: 1fr;
            }

            /* Admin responsive */
            .admin-panel {
                flex-direction: column;
            }
            
            .admin-sidebar {
                width: 100%;
                order: 2;
            }
            
            .admin-main {
                order: 1;
            }
            
            .admin-top-bar {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }
            
            .admin-stats {
                grid-template-columns: 1fr;
            }
        }

        /* Animations */
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes slideIn {
            from {
                transform: translateX(-100%);
            }
            to {
                transform: translateX(0);
            }
        }

        .animate-fadeIn {
            animation: fadeIn 0.6s ease forwards;
        }

        .animate-slideIn {
            animation: slideIn 0.5s ease forwards;
        }

        .animate-bounce {
            animation: bounce 2s infinite;
        }

        .fade-in {
            animation: fadeIn 0.6s ease-out;
        }
    </style>
</head>
<body>
    <div id="app">
        <!-- Welcome Screen -->
        <div id="welcomeScreen" class="welcome-screen">
            <div class="welcome-content">
                <div class="welcome-logo">📚</div>
                <h1 class="welcome-title">Irecê English</h1>
                <p class="welcome-subtitle">Sistema interativo de aprendizado de inglês com flashcards, frases, textos e verbos para uma experiência completa de ensino</p>
                <div class="welcome-buttons">
                    <button class="welcome-btn student" onclick="showStudentDashboard()">
                        <i class="fas fa-graduation-cap"></i>
                        Área do Estudante
                    </button>
                    <button class="welcome-btn admin" onclick="showAdminLogin()">
                        <i class="fas fa-user-shield"></i>
                        Painel Administrativo
                    </button>
                </div>
            </div>
        </div>

        <!-- Student Dashboard -->
        <div id="studentDashboard" class="student-dashboard hidden">
            <!-- Header -->
            <header class="header">
                <div class="header-content">
                    <div class="logo">
                        <div class="logo-icon">📚</div>
                        <div class="logo-text">
                            <h1>Irecê English</h1>
                            <p>Aprenda inglês do zero</p>
                        </div>
                    </div>

                    <nav>
                        <ul class="nav-links">
                            <li><a href="#" onclick="showStudentSection('dashboard')" class="active">
                                <i class="fas fa-chart-pie"></i> Dashboard
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('flashcards')">
                                <i class="fas fa-clone"></i> Flashcards
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('phrases')">
                                <i class="fas fa-comments"></i> Frases
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('reading')">
                                <i class="fas fa-book-open"></i> Leitura
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('verbos')">
                                <i class="fas fa-language"></i> Verbos
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('subscription')">
                                <i class="fas fa-credit-card"></i> Assinatura
                            </a></li>
                        </ul>
                    </nav>

                    <div class="user-info">
                        <div class="stats">
                            <div class="stat-item">
                                <i class="fas fa-fire"></i>
                                <span>7 sequência</span>
                            </div>
                            <div class="stat-item">
                                <i class="fas fa-chart-line"></i>
                                <span>156 práticas</span>
                            </div>
                        </div>
                        <div class="user-profile">
                            <div class="user-avatar">
                                <i class="fas fa-user"></i>
                            </div>
                            <div>
                                <div style="font-weight: 600;">PAULO DUARTE</div>
                                <div style="font-size: 0.75rem; opacity: 0.8;">pauloduarteirece@hotmail.com</div>
                            </div>
                        </div>
                    </div>
                </div>
            </header>

            <div class="layout">
                <!-- Sidebar -->
                <aside class="sidebar">
                    <div class="sidebar-section">
                        <h3 class="sidebar-title">MENU PRINCIPAL</h3>
                        <ul class="sidebar-menu">
                            <li><a href="#" onclick="showStudentSection('dashboard')" class="active">
                                <i class="fas fa-chart-pie"></i> Dashboard
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('flashcards')">
                                <i class="fas fa-clone"></i> Flashcards
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('phrases')">
                                <i class="fas fa-comments"></i> Frases
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('reading')">
                                <i class="fas fa-book-open"></i> Leitura
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('verbos')">
                                <i class="fas fa-language"></i> Verbos Mais Usados
                            </a></li>
                        </ul>
                    </div>

                    <div class="sidebar-section">
                        <h3 class="sidebar-title">ESTATÍSTICAS</h3>
                        <ul class="sidebar-menu">
                            <li><a href="#" onclick="showStudentSection('progress')">
                                <i class="fas fa-trophy"></i> Meu Progresso
                            </a></li>
                            <li><a href="#" onclick="showStudentSection('achievements')">
                                <i class="fas fa-medal"></i> Conquistas
                            </a></li>
                        </ul>
                    </div>

                    <div class="sidebar-section">
                        <h3 class="sidebar-title">ASSINATURA</h3>
                        <ul class="sidebar-menu">
                            <li><a href="#" onclick="showStudentSection('subscription')">
                                <i class="fas fa-credit-card"></i> Gerenciar Planos
                            </a></li>
                            <li><a href="#" onclick="showUserLogin()">
                                <i class="fas fa-sign-in-alt"></i> Login
                            </a></li>
                        </ul>
                    </div>

                    <div class="sidebar-section">
                        <h3 class="sidebar-title">ADMINISTRAÇÃO</h3>
                        <ul class="sidebar-menu">
                            <li><a href="#" onclick="showAdminLogin()">
                                <i class="fas fa-lock"></i> Acesso Admin
                            </a></li>
                        </ul>
                    </div>

                    <div class="progress-card">
                        <h4 style="font-weight: 600; margin-bottom: 0.5rem;">Seu Progresso</h4>
                        <div style="display: flex; justify-content: space-between; font-size: 0.875rem; margin-bottom: 0.25rem;">
                            <span>85% concluído</span>
                            <span>Nível: Intermediário</span>
                        </div>
                        <div class="progress-bar">
                            <div class="progress-fill"></div>
                        </div>
                    </div>
                </aside>

                <!-- Main Content -->
                <main class="main-content">
                    <!-- Dashboard Section -->
                    <div id="student-dashboard-section" class="section">
                        <div style="text-align: center; padding: 2rem 0;">
                            <div style="font-size: 4rem; margin-bottom: 1rem;">👋</div>
                            <h1 style="font-size: 2.5rem; font-weight: 700; margin-bottom: 1rem;">Bom dia, Estudante!</h1>
                            <p style="font-size: 1.25rem; color: var(--text-secondary); margin-bottom: 1rem;">A consistência é a chave para o sucesso! ✨</p>
                            <div style="display: inline-flex; align-items: center; background: rgba(124, 58, 237, 0.1); color: var(--primary); padding: 0.5rem 1rem; border-radius: 2rem;">
                                <i class="fas fa-clock" style="margin-right: 0.5rem;"></i>
                                <span>Última sessão: hoje</span>
                            </div>
                        </div>

                        <div class="stats-grid">
                            <div class="stat-card blue">
                                <div class="stat-info">
                                    <h3>8</h3>
                                    <p>Total de Cards</p>
                                </div>
                                <div class="stat-icon">🃏</div>
                            </div>
                            <div class="stat-card green">
                                <div class="stat-info">
                                    <h3>8</h3>
                                    <p>Cards Aprendidos</p>
                                </div>
                                <div class="stat-icon">✅</div>
                            </div>
                            <div class="stat-card orange">
                                <div class="stat-info">
                                    <h3>15</h3>
                                    <p>Verbos Dominados</p>
                                </div>
                                <div class="stat-icon">🔥</div>
                            </div>
                            <div class="stat-card purple">
                                <div class="stat-info">
                                    <h3>85%</h3>
                                    <p>Nível de Domínio</p>
                                </div>
                                <div class="stat-icon">🏆</div>
                            </div>
                        </div>

                        <div style="margin-bottom: 2rem;">
                            <h2 style="font-size: 2rem; font-weight: 700; margin-bottom: 1.5rem;">Ações Rápidas</h2>
                            <div class="quick-actions">
                                <a href="#" onclick="showStudentSection('flashcards')" class="quick-action blue">
                                    <div class="quick-action-icon">🃏</div>
                                    <h3 class="quick-action-title">Praticar Flashcards</h3>
                                    <p class="quick-action-description">Continue aprendendo novas palavras</p>
                                </a>
                                <a href="#" onclick="showStudentSection('phrases')" class="quick-action green">
                                    <div class="quick-action-icon">💬</div>
                                    <h3 class="quick-action-title">Estudar Frases</h3>
                                    <p class="quick-action-description">Pratique frases do cotidiano</p>
                                </a>
                                <a href="#" onclick="showStudentSection('verbos')" class="quick-action red">
                                    <div class="quick-action-icon">🔥</div>
                                    <h3 class="quick-action-title">Verbos Mais Usados</h3>
                                    <p class="quick-action-description">Domine os verbos essenciais</p>
                                </a>
                                <a href="#" onclick="showStudentSection('reading')" class="quick-action orange">
                                    <div class="quick-action-icon">📖</div>
                                    <h3 class="quick-action-title">Praticar Leitura</h3>
                                    <p class="quick-action-description">Textos para melhorar compreensão</p>
                                </a>
                                <a href="#" onclick="showStudentSection('subscription')" class="quick-action purple">
                                    <div class="quick-action-icon">💳</div>
                                    <h3 class="quick-action-title">Área de Assinatura</h3>
                                    <p class="quick-action-description">Desbloqueie recursos exclusivos</p>
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- Flashcards Section -->
                    <div id="student-flashcards-section" class="section hidden">
                        <div style="text-align: center; margin-bottom: 2rem;">
                            <div style="font-size: 4rem; margin-bottom: 1rem;">🃏</div>
                            <h1 style="font-size: 2rem; font-weight: 700; margin-bottom: 0.5rem;">Flashcards Interativos</h1>
                            <p style="color: var(--text-secondary);">Aprenda novas palavras com pronúncia e imagens</p>
                        </div>

                        <div class="stats-grid">
                            <div class="stat-card blue">
                                <div class="stat-info">
                                    <h3>8</h3>
                                    <p>Total</p>
                                </div>
                                <div class="stat-icon">📊</div>
                            </div>
                            <div class="stat-card green">
                                <div class="stat-info">
                                    <h3>8</h3>
                                    <p>Aprendidas</p>
                                </div>
                                <div class="stat-icon">✅</div>
                            </div>
                            <div class="stat-card pink">
                                <div class="stat-info">
                                    <h3>0</h3>
                                    <p>Favoritas</p>
                                </div>
                                <div class="stat-icon">❤️</div>
                            </div>
                            <div class="stat-card purple">
                                <div class="stat-info">
                                    <h3>85%</h3>
                                    <p>Progresso</p>
                                </div>
                                <div class="stat-icon">📈</div>
                            </div>
                        </div>

                        <div class="card">
                            <div class="filters">
                                <select class="filter-select">
                                    <option>Todas as Categorias</option>
                                    <option>Frutas</option>
                                    <option>Animais</option>
                                    <option>Objetos</option>
                                    <option>Lugares</option>
                                    <option>Bebidas</option>
                                    <option>Natureza</option>
                                    <option>Comida</option>
                                </select>
                                
                                <button class="filter-btn">
                                    <i class="fas fa-heart"></i>
                                    <span>Favoritos</span>
                                </button>

                                <button class="filter-btn add-btn">
                                    <i class="fas fa-plus"></i>
                                    <span>Adicionar Flashcard</span>
                                </button>
                            </div>
                        </div>

                        <div class="flashcards-grid">
                            <div class="flashcard">
                                <div class="flashcard-image" style="background: url('https://images.pexels.com/photos/102104/pexels-photo-102104.jpeg?auto=compress&cs=tinysrgb&w=400') center/cover;">
                                    <div class="flashcard-badges">
                                        <span class="badge success">✅ Aprendida</span>
                                        <div class="flashcard-actions">
                                            <button class="action-btn" onclick="toggleFavorite(this)">🤍</button>
                                            <button class="action-btn">🗑️</button>
                                        </div>
                                    </div>
                                    <div style="position: absolute; bottom: 0.5rem; left: 0.5rem;">
                                        <span class="badge primary">Frutas</span>
                                    </div>
                                </div>
                                <div class="flashcard-content">
                                    <div class="flashcard-word">apple</div>
                                    <div class="flashcard-pronunciation">/æp.əl/</div>
                                    <div class="flashcard-translation">maçã</div>
                                    <div class="flashcard-controls">
                                        <button class="btn btn-primary" onclick="playAudio('apple')">
                                            <i class="fas fa-volume-up"></i> Ouvir
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <div class="flashcard">
                                <div class="flashcard-image" style="background: url('https://images.pexels.com/photos/159711/books-bookstore-book-reading-159711.jpeg?auto=compress&cs=tinysrgb&w=400') center/cover;">
                                    <div class="flashcard-badges">
                                        <span class="badge success">✅ Aprendida</span>
                                        <div class="flashcard-actions">
                                            <button class="action-btn" onclick="toggleFavorite(this)">🤍</button>
                                            <button class="action-btn">🗑️</button>
                                        </div>
                                    </div>
                                    <div style="position: absolute; bottom: 0.5rem; left: 0.5rem;">
                                        <span class="badge primary">Objetos</span>
                                    </div>
                                </div>
                                <div class="flashcard-content">
                                    <div class="flashcard-word">book</div>
                                    <div class="flashcard-pronunciation">/bʊk/</div>
                                    <div class="flashcard-translation">livro</div>
                                    <div class="flashcard-controls">
                                        <button class="btn btn-primary" onclick="playAudio('book')">
                                            <i class="fas fa-volume-up"></i> Ouvir
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <div class="flashcard">
                                <div class="flashcard-image" style="background: url('https://images.pexels.com/photos/104827/cat-pet-animal-domestic-104827.jpeg?auto=compress&cs=tinysrgb&w=400') center/cover;">
                                    <div class="flashcard-badges">
                                        <span class="badge success">✅ Aprendida</span>
                                        <div class="flashcard-actions">
                                            <button class="action-btn" onclick="toggleFavorite(this)">🤍</button>
                                            <button class="action-btn">🗑️</button>
                                        </div>
                                    </div>
                                    <div style="position: absolute; bottom: 0.5rem; left: 0.5rem;">
                                        <span class="badge primary">Animais</span>
                                    </div>
                                </div>
                                <div class="flashcard-content">
                                    <div class="flashcard-word">cat</div>
                                    <div class="flashcard-pronunciation">/kæt/</div>
                                    <div class="flashcard-translation">gato</div>
                                    <div class="flashcard-controls">
                                        <button class="btn btn-primary" onclick="playAudio('cat')">
                                            <i class="fas fa-volume-up"></i> Ouvir
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <div class="flashcard">
                                <div class="flashcard-image" style="background: url('https://images.pexels.com/photos/106399/pexels-photo-106399.jpeg?auto=compress&cs=tinysrgb&w=400') center/cover;">
                                    <div class="flashcard-badges">
                                        <span class="badge success">✅ Aprendida</span>
                                        <div class="flashcard-actions">
                                            <button class="action-btn" onclick="toggleFavorite(this)">🤍</button>
                                            <button class="action-btn">🗑️</button>
                                        </div>
                                    </div>
                                    <div style="position: absolute; bottom: 0.5rem; left: 0.5rem;">
                                        <span class="badge primary">Lugares</span>
                                    </div>
                                </div>
                                <div class="flashcard-content">
                                    <div class="flashcard-word">house</div>
                                    <div class="flashcard-pronunciation">/haʊs/</div>
                                    <div class="flashcard-translation">casa</div>
                                    <div class="flashcard-controls">
                                        <button class="btn btn-primary" onclick="playAudio('house')">
                                            <i class="fas fa-volume-up"></i> Ouvir
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Phrases Section -->
                    <div id="student-phrases-section" class="section hidden">
                        <div style="text-align: center; margin-bottom: 2rem;">
                            <div style="font-size: 4rem; margin-bottom: 1rem;">💬</div>
                            <h1 style="font-size: 2rem; font-weight: 700; margin-bottom: 0.5rem;">Frases do Cotidiano</h1>
                            <p style="color: var(--text-secondary);">Pratique frases essenciais para conversação em inglês</p>
                        </div>

                        <div class="stats-grid">
                            <div class="stat-card blue">
                                <div class="stat-info">
                                    <h3>6</h3>
                                    <p>Total de Frases</p>
                                </div>
                                <div class="stat-icon">💬</div>
                            </div>
                            <div class="stat-card green">
                                <div class="stat-info">
                                    <h3>3</h3>
                                    <p>Fáceis</p>
                                </div>
                                <div class="stat-icon">😊</div>
                            </div>
                            <div class="stat-card purple">
                                <div class="stat-info">
                                    <h3>2</h3>
                                    <p>Médias</p>
                                </div>
                                <div class="stat-icon">😐</div>
                            </div>
                            <div class="stat-card pink">
                                <div class="stat-info">
                                    <h3>1</h3>
                                    <p>Difíceis</p>
                                </div>
                                <div class="stat-icon">😅</div>
                            </div>
                        </div>

                        <div class="card">
                            <div class="filters">
                                <select class="filter-select">
                                    <option>Todas as Categorias</option>
                                    <option>Cumprimentos</option>
                                    <option>Restaurante</option>
                                    <option>Lugares</option>
                                    <option>Conversação</option>
                                </select>
                                
                                <select class="filter-select">
                                    <option>Todas as Dificuldades</option>
                                    <option>Fácil</option>
                                    <option>Médio</option>
                                    <option>Difícil</option>
                                </select>
                                
                                <button class="filter-btn">
                                    <i class="fas fa-heart"></i>
                                    <span>Favoritos</span>
                                </button>

                                <button class="filter-btn add-btn">
                                    <i class="fas fa-plus"></i>
                                    <span>Adicionar Frase</span>
                                </button>
                            </div>
                        </div>

                        <div class="phrases-section">
                            <div class="section-title">
                                <div class="section-icon">4</div>
                                <h2 style="font-size: 1.5rem; font-weight: 700;">Cumprimentos</h2>
                            </div>
                            
                            <div class="phrases-grid">
                                <div class="phrase-card">
                                    <div class="phrase-header">
                                        <span class="difficulty-badge easy">Fácil</span>
                                        <div class="phrase-actions">
                                            <button class="action-btn">❤️</button>
                                            <button class="action-btn">🗑️</button>
                                        </div>
                                    </div>
                                    <h3 class="phrase-english">Hello, how are you?</h3>
                                    <p class="phrase-translation">Olá, como você está?</p>
                                    <div class="flashcard-controls">
                                        <button class="btn btn-primary" onclick="playAudio('Hello, how are you?')">
                                            <i class="fas fa-volume-up"></i> Ouvir Frase
                                        </button>
                                    </div>
                                </div>

                                <div class="phrase-card">
                                    <div class="phrase-header">
                                        <span class="difficulty-badge easy">Fácil</span>
                                        <div class="phrase-actions">
                                            <button class="action-btn">🤍</button>
                                            <button class="action-btn">🗑️</button>
                                        </div>
                                    </div>
                                    <h3 class="phrase-english">What's your name?</h3>
                                    <p class="phrase-translation">Qual é o seu nome?</p>
                                    <div class="flashcard-controls">
                                        <button class="btn btn-primary" onclick="playAudio('What is your name?')">
                                            <i class="fas fa-volume-up"></i> Ouvir Frase
                                        </button>
                                    </div>
                                </div>

                                <div class="phrase-card">
                                    <div class="phrase-header">
                                        <span class="difficulty-badge easy">Fácil</span>
                                        <div class="phrase-actions">
                                            <button class="action-btn">🤍</button>
                                            <button class="action-btn">🗑️</button>
                                        </div>
                                    </div>
                                    <h3 class="phrase-english">Can you help me, please?</h3>
                                    <p class="phrase-translation">Você pode me ajudar, por favor?</p>
                                    <div class="flashcard-controls">
                                        <button class="btn btn-primary" onclick="playAudio('Can you help me, please?')">
                                            <i class="fas fa-volume-up"></i> Ouvir Frase
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="phrases-section">
                            <div class="section-title">
                                <div class="section-icon">2</div>
                                <h2 style="font-size: 1.5rem; font-weight: 700;">Outras Categorias</h2>
                            </div>
                            
                            <div class="phrases-grid">
                                <div class="phrase-card">
                                    <div class="phrase-header">
                                        <span class="difficulty-badge medium">Médio</span>
                                        <div class="phrase-actions">
                                            <button class="action-btn">🤍</button>
                                            <button class="action-btn">🗑️</button>
                                        </div>
                                    </div>
                                    <h3 class="phrase-english">I would like to order food</h3>
                                    <p class="phrase-translation">Eu gostaria de pedir comida</p>
                                    <div class="flashcard-controls">
                                        <button class="btn btn-primary" onclick="playAudio('I would like to order food')">
                                            <i class="fas fa-volume-up"></i> Ouvir Frase
                                        </button>
                                    </div>
                                </div>

                                <div class="phrase-card">
                                    <div class="phrase-header">
                                        <span class="difficulty-badge hard">Difícil</span>
                                        <div class="phrase-actions">
                                            <button class="action-btn">🤍</button>
                                            <button class="action-btn">🗑️</button>
                                        </div>
                                    </div>
                                    <h3 class="phrase-english">I don't understand</h3>
                                    <p class="phrase-translation">Eu não entendo</p>
                                    <div class="flashcard-controls">
                                        <button class="btn btn-primary" onclick="playAudio('I do not understand')">
                                            <i class="fas fa-volume-up"></i> Ouvir Frase
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Reading Section -->
                    <div id="student-reading-section" class="section hidden">
                        <div style="text-align: center; margin-bottom: 2rem;">
                            <div style="font-size: 4rem; margin-bottom: 1rem;">📖</div>
                            <h1 style="font-size: 2rem; font-weight: 700; margin-bottom: 0.5rem;">Textos para Leitura</h1>
                            <p style="color: var(--text-secondary);">Pratique sua compreensão de texto em inglês!</p>
                        </div>

                        <div class="stats-grid">
                            <div class="stat-card blue">
                                <div class="stat-info">
                                    <h3>4</h3>
                                    <p>Total de Textos</p>
                                </div>
                                <div class="stat-icon">📚</div>
                            </div>
                            <div class="stat-card green">
                                <div class="stat-info">
                                    <h3>2</h3>
                                    <p>Lidos</p>
                                </div>
                                <div class="stat-icon">✅</div>
                            </div>
                            <div class="stat-card purple">
                                <div class="stat-info">
                                    <h3>2</h3>
                                    <p>Iniciante</p>
                                </div>
                                <div class="stat-icon">🟢</div>
                            </div>
                            <div class="stat-card pink">
                                <div class="stat-info">
                                    <h3>1</h3>
                                    <p>Avançado</p>
                                </div>
                                <div class="stat-icon">🔴</div>
                            </div>
                        </div>

                        <div class="card">
                            <div class="filters">
                                <select class="filter-select">
                                    <option>Todos os Níveis</option>
                                    <option>Iniciante</option>
                                    <option>Intermediário</option>
                                    <option>Avançado</option>
                                </select>
                                
                                <button class="filter-btn">
                                    <i class="fas fa-heart"></i>
                                    <span>Favoritos</span>
                                </button>

                                <button class="filter-btn add-btn" onclick="showAddReadingModal()">
                                    <i class="fas fa-plus"></i>
                                    <span>Adicionar Texto</span>
                                </button>
                            </div>
                        </div>

                        <div class="reading-text">
                            <div class="reading-header">
                                <div class="reading-title">
                                    <h3>My Daily Routine</h3>
                                    <span class="level-badge beginner">Iniciante</span>
                                    <span class="badge success">✅ Lido</span>
                                </div>
                                <div class="phrase-actions">
                                    <button class="action-btn">❤️</button>
                                    <button class="action-btn">📖</button>
                                    <button class="action-btn">🗑️</button>
                                </div>
                            </div>

                            <div class="reading-content">
                                <h4>Texto em Inglês:</h4>
                                <p class="reading-text-content">
                                    I wake up at 7 o'clock every morning. First, I take a shower and get dressed. Then I have breakfast with my family. After breakfast, I go to work by bus. I usually have lunch at a restaurant near my office. In the evening, I like to watch TV or read a book before going to bed.
                                </p>
                                
                                <div class="reading-controls">
                                    <button class="btn btn-primary" onclick="playAudio('I wake up at 7 o clock every morning')">
                                        <i class="fas fa-volume-up"></i> Ouvir Texto
                                    </button>
                                    <button class="btn btn-primary" onclick="toggleTranslation('translation1')">
                                        <i class="fas fa-language"></i> Mostrar Tradução
                                    </button>
                                </div>
                            </div>

                            <div id="translation1" class="translation-section hidden">
                                <h4>Tradução:</h4>
                                <p class="translation-text">
                                    Eu acordo às 7 horas todas as manhãs. Primeiro, tomo banho e me visto. Depois, tomo café da manhã com minha família. Após o café da manhã, vou para o trabalho de ônibus. Normalmente almoço em um restaurante perto do meu escritório. À noite, gosto de assistir TV ou ler um livro antes de dormir.
                                </p>
                            </div>
                        </div>

                        <div class="reading-text">
                            <div class="reading-header">
                                <div class="reading-title">
                                    <h3>The Weather Today</h3>
                                    <span class="level-badge beginner">Iniciante</span>
                                    <span class="badge success">✅ Lido</span>
                                    <span style="color: #ec4899;">❤️</span>
                                </div>
                                <div class="phrase-actions">
                                    <button class="action-btn">❤️</button>
                                    <button class="action-btn">📖</button>
                                    <button class="action-btn">🗑️</button>
                                </div>
                            </div>

                            <div class="reading-content">
                                <h4>Texto em Inglês:</h4>
                                <p class="reading-text-content">
                                    Today is a beautiful sunny day. The sky is blue and there are no clouds. It's warm but not too hot. Many people are walking in the park. Children are playing and laughing. Some people are reading books under the trees. Others are having picnics with their families. I love days like this because everyone seems happy.
                                </p>
                                
                                <div class="reading-controls">
                                    <button class="btn btn-primary" onclick="playAudio('Today is a beautiful sunny day')">
                                        <i class="fas fa-volume-up"></i> Ouvir Texto
                                    </button>
                                    <button class="btn btn-primary" onclick="toggleTranslation('translation2')">
                                        <i class="fas fa-language"></i> Mostrar Tradução
                                    </button>
                                </div>
                            </div>

                            <div id="translation2" class="translation-section hidden">
                                <h4>Tradução:</h4>
                                <p class="translation-text">
                                    Hoje é um lindo dia ensolarado. O céu está azul e não há nuvens. Está quente mas não muito quente. Muitas pessoas estão caminhando no parque. Crianças estão brincando e rindo. Algumas pessoas estão lendo livros sob as árvores. Outras estão fazendo piqueniques com suas famílias. Eu amo dias assim porque todos parecem felizes.
                                </p>
                            </div>
                        </div>

                        <div class="reading-text">
                            <div class="reading-header">
                                <div class="reading-title">
                                    <h3>Learning English</h3>
                                    <span class="level-badge intermediate">Intermediário</span>
                                </div>
                                <div class="phrase-actions">
                                    <button class="action-btn">🤍</button>
                                    <button class="action-btn">📚</button>
                                    <button class="action-btn">🗑️</button>
                                </div>
                            </div>

                            <div class="reading-content">
                                <h4>Texto em Inglês:</h4>
                                <p class="reading-text-content">
                                    Learning English can be challenging but also very rewarding. There are many different ways to improve your English skills. You can read books, watch movies, listen to music, or practice speaking with native speakers. The most important thing is to practice every day, even if it's just for a few minutes. Don't be afraid to make mistakes - they are part of the learning process.
                                </p>
                                
                                <div class="reading-controls">
                                    <button class="btn btn-primary" onclick="playAudio('Learning English can be challenging but also very rewarding')">
                                        <i class="fas fa-volume-up"></i> Ouvir Texto
                                    </button>
                                    <button class="btn btn-primary" onclick="toggleTranslation('translation3')">
                                        <i class="fas fa-language"></i> Mostrar Tradução
                                    </button>
                                </div>
                            </div>

                            <div id="translation3" class="translation-section hidden">
                                <h4>Tradução:</h4>
                                <p class="translation-text">
                                    Aprender inglês pode ser desafiador mas também muito gratificante. Há muitas maneiras diferentes de melhorar suas habilidades em inglês. Você pode ler livros, assistir filmes, ouvir música ou praticar conversação com falantes nativos. O mais importante é praticar todos os dias, mesmo que seja por apenas alguns minutos. Não tenha medo de cometer erros - eles fazem parte do processo de aprendizagem.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- Verbos Section -->
                    <div id="student-verbos-section" class="section hidden">
                        <div style="text-align: center; margin-bottom: 2rem;">
                            <div style="font-size: 4rem; margin-bottom: 1rem;">🔥</div>
                            <h1 style="font-size: 2rem; font-weight: 700; margin-bottom: 0.5rem;">Verbos Mais Usados em Inglês</h1>
                            <p style="color: var(--text-secondary);">Domine os verbos essenciais com pronúncia e conjugações</p>
                        </div>

                        <div class="stats-grid">
                            <div class="stat-card blue">
                                <div class="stat-info">
                                    <h3>15</h3>
                                    <p>Total de Verbos</p>
                                </div>
                                <div class="stat-icon">📚</div>
                            </div>
                            <div class="stat-card green">
                                <div class="stat-info">
                                    <h3>10</h3>
                                    <p>Dominados</p>
                                </div>
                                <div class="stat-icon">✅</div>
                            </div>
                            <div class="stat-card orange">
                                <div class="stat-info">
                                    <h3>5</h3>
                                    <p>Favoritos</p>
                                </div>
                                <div class="stat-icon">❤️</div>
                            </div>
                            <div class="stat-card purple">
                                <div class="stat-info">
                                    <h3>67%</h3>
                                    <p>Progresso</p>
                                </div>
                                <div class="stat-icon">📈</div>
                            </div>
                        </div>

                        <div class="card">
                            <div class="filters">
                                <select class="filter-select">
                                    <option>Todos os Verbos</option>
                                    <option>Verbos Básicos</option>
                                    <option>Verbos de Ação</option>
                                    <option>Verbos Irregulares</option>
                                </select>
                                
                                <button class="filter-btn">
                                    <i class="fas fa-heart"></i>
                                    <span>Favoritos</span>
                                </button>

                                <button class="filter-btn add-btn" onclick="showAddVerbModal()">
                                    <i class="fas fa-plus"></i>
                                    <span>Adicionar Verbo</span>
                                </button>
                            </div>
                        </div>

                        <div class="verbos-grid">
                            <!-- To Be -->
                            <div class="verbo-card">
                                <div class="verbo-header">
                                    <div>
                                        <div class="verbo-main">to be</div>
                                        <div class="verbo-translation">ser ou estar</div>
                                    </div>
                                    <div class="verbo-actions">
                                        <button class="action-btn" onclick="playAudio('to be')">
                                            <i class="fas fa-volume-up"></i>
                                        </button>
                                        <button class="action-btn" onclick="toggleFavoriteVerb(this)">🤍</button>
                                    </div>
                                </div>
                                <div class="verbo-content">
                                    <div class="conjugation-section">
                                        <div class="conjugation-title">
                                            <i class="fas fa-clock"></i> Presente Simples
                                        </div>
                                        <div class="conjugation-list">
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">I am</span>
                                                <span class="conjugation-portuguese">Eu sou/estou</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('I am')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">You are</span>
                                                <span class="conjugation-portuguese">Você é/está</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('You are')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">He/She is</span>
                                                <span class="conjugation-portuguese">Ele/Ela é/está</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('He is')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">We are</span>
                                                <span class="conjugation-portuguese">Nós somos/estamos</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('We are')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">They are</span>
                                                <span class="conjugation-portuguese">Eles são/estão</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('They are')">▶️</button>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="verbo-controls">
                                        <button class="btn btn-favorite" onclick="saveVerb('to be')">
                                            <i class="fas fa-save"></i> Salvar
                                        </button>
                                        <button class="btn btn-primary" onclick="showVerbConjugations('to be')">
                                            <i class="fas fa-eye"></i> Ver Mais
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <!-- To Have -->
                            <div class="verbo-card">
                                <div class="verbo-header">
                                    <div>
                                        <div class="verbo-main">to have</div>
                                        <div class="verbo-translation">ter</div>
                                    </div>
                                    <div class="verbo-actions">
                                        <button class="action-btn" onclick="playAudio('to have')">
                                            <i class="fas fa-volume-up"></i>
                                        </button>
                                        <button class="action-btn" onclick="toggleFavoriteVerb(this)">🤍</button>
                                    </div>
                                </div>
                                <div class="verbo-content">
                                    <div class="conjugation-section">
                                        <div class="conjugation-title">
                                            <i class="fas fa-clock"></i> Presente Simples
                                        </div>
                                        <div class="conjugation-list">
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">I have</span>
                                                <span class="conjugation-portuguese">Eu tenho</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('I have')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">You have</span>
                                                <span class="conjugation-portuguese">Você tem</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('You have')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">He/She has</span>
                                                <span class="conjugation-portuguese">Ele/Ela tem</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('He has')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">We have</span>
                                                <span class="conjugation-portuguese">Nós temos</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('We have')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">They have</span>
                                                <span class="conjugation-portuguese">Eles têm</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('They have')">▶️</button>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="verbo-controls">
                                        <button class="btn btn-favorite" onclick="saveVerb('to have')">
                                            <i class="fas fa-save"></i> Salvar
                                        </button>
                                        <button class="btn btn-primary" onclick="showVerbConjugations('to have')">
                                            <i class="fas fa-eye"></i> Ver Mais
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <!-- To Go -->
                            <div class="verbo-card">
                                <div class="verbo-header">
                                    <div>
                                        <div class="verbo-main">to go</div>
                                        <div class="verbo-translation">ir</div>
                                    </div>
                                    <div class="verbo-actions">
                                        <button class="action-btn" onclick="playAudio('to go')">
                                            <i class="fas fa-volume-up"></i>
                                        </button>
                                        <button class="action-btn" onclick="toggleFavoriteVerb(this)">❤️</button>
                                    </div>
                                </div>
                                <div class="verbo-content">
                                    <div class="conjugation-section">
                                        <div class="conjugation-title">
                                            <i class="fas fa-clock"></i> Futuro Simples
                                        </div>
                                        <div class="conjugation-list">
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">I will go</span>
                                                <span class="conjugation-portuguese">Eu irei</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('I will go')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">You will go</span>
                                                <span class="conjugation-portuguese">Você irá</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('You will go')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">He/She will go</span>
                                                <span class="conjugation-portuguese">Ele/Ela irá</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('He will go')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">We will go</span>
                                                <span class="conjugation-portuguese">Nós iremos</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('We will go')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">They will go</span>
                                                <span class="conjugation-portuguese">Eles irão</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('They will go')">▶️</button>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="verbo-controls">
                                        <button class="btn btn-save" onclick="saveVerb('to go')">
                                            <i class="fas fa-save"></i> Salvar
                                        </button>
                                        <button class="btn btn-primary" onclick="showVerbConjugations('to go')">
                                            <i class="fas fa-eye"></i> Ver Mais
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <!-- To Do -->
                            <div class="verbo-card">
                                <div class="verbo-header">
                                    <div>
                                        <div class="verbo-main">to do</div>
                                        <div class="verbo-translation">fazer</div>
                                    </div>
                                    <div class="verbo-actions">
                                        <button class="action-btn" onclick="playAudio('to do')">
                                            <i class="fas fa-volume-up"></i>
                                        </button>
                                        <button class="action-btn" onclick="toggleFavoriteVerb(this)">🤍</button>
                                    </div>
                                </div>
                                <div class="verbo-content">
                                    <div class="conjugation-section">
                                        <div class="conjugation-title">
                                            <i class="fas fa-clock"></i> Presente Simples
                                        </div>
                                        <div class="conjugation-list">
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">I do</span>
                                                <span class="conjugation-portuguese">Eu faço</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('I do')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">You do</span>
                                                <span class="conjugation-portuguese">Você faz</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('You do')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">He/She does</span>
                                                <span class="conjugation-portuguese">Ele/Ela faz</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('He does')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">We do</span>
                                                <span class="conjugation-portuguese">Nós fazemos</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('We do')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">They do</span>
                                                <span class="conjugation-portuguese">Eles fazem</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('They do')">▶️</button>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="verbo-controls">
                                        <button class="btn btn-favorite" onclick="saveVerb('to do')">
                                            <i class="fas fa-save"></i> Salvar
                                        </button>
                                        <button class="btn btn-primary" onclick="showVerbConjugations('to do')">
                                            <i class="fas fa-eye"></i> Ver Mais
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <!-- To Say -->
                            <div class="verbo-card">
                                <div class="verbo-header">
                                    <div>
                                        <div class="verbo-main">to say</div>
                                        <div class="verbo-translation">dizer</div>
                                    </div>
                                    <div class="verbo-actions">
                                        <button class="action-btn" onclick="playAudio('to say')">
                                            <i class="fas fa-volume-up"></i>
                                        </button>
                                        <button class="action-btn" onclick="toggleFavoriteVerb(this)">🤍</button>
                                    </div>
                                </div>
                                <div class="verbo-content">
                                    <div class="conjugation-section">
                                        <div class="conjugation-title">
                                            <i class="fas fa-clock"></i> Presente Simples
                                        </div>
                                        <div class="conjugation-list">
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">I say</span>
                                                <span class="conjugation-portuguese">Eu digo</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('I say')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">You say</span>
                                                <span class="conjugation-portuguese">Você diz</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('You say')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">He/She says</span>
                                                <span class="conjugation-portuguese">Ele/Ela diz</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('He says')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">We say</span>
                                                <span class="conjugation-portuguese">Nós dizemos</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('We say')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">They say</span>
                                                <span class="conjugation-portuguese">Eles dizem</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('They say')">▶️</button>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="verbo-controls">
                                        <button class="btn btn-favorite" onclick="saveVerb('to say')">
                                            <i class="fas fa-save"></i> Salvar
                                        </button>
                                        <button class="btn btn-primary" onclick="showVerbConjugations('to say')">
                                            <i class="fas fa-eye"></i> Ver Mais
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <!-- To See -->
                            <div class="verbo-card">
                                <div class="verbo-header">
                                    <div>
                                        <div class="verbo-main">to see</div>
                                        <div class="verbo-translation">ver</div>
                                    </div>
                                    <div class="verbo-actions">
                                        <button class="action-btn" onclick="playAudio('to see')">
                                            <i class="fas fa-volume-up"></i>
                                        </button>
                                        <button class="action-btn" onclick="toggleFavoriteVerb(this)">❤️</button>
                                    </div>
                                </div>
                                <div class="verbo-content">
                                    <div class="conjugation-section">
                                        <div class="conjugation-title">
                                            <i class="fas fa-clock"></i> Presente Simples
                                        </div>
                                        <div class="conjugation-list">
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">I see</span>
                                                <span class="conjugation-portuguese">Eu vejo</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('I see')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">You see</span>
                                                <span class="conjugation-portuguese">Você vê</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('You see')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">He/She sees</span>
                                                <span class="conjugation-portuguese">Ele/Ela vê</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('He sees')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">We see</span>
                                                <span class="conjugation-portuguese">Nós vemos</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('We see')">▶️</button>
                                            </div>
                                            <div class="conjugation-item">
                                                <span class="conjugation-english">They see</span>
                                                <span class="conjugation-portuguese">Eles veem</span>
                                                <button class="play-conjugation-btn" onclick="playAudio('They see')">▶️</button>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="verbo-controls">
                                        <button class="btn btn-save" onclick="saveVerb('to see')">
                                            <i class="fas fa-save"></i> Salvar
                                        </button>
                                        <button class="btn btn-primary" onclick="showVerbConjugations('to see')">
                                            <i class="fas fa-eye"></i> Ver Mais
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Subscription Section -->
                    <div id="student-subscription-section" class="section hidden">
                        <div style="text-align: center; padding: 2rem 0;">
                            <div style="font-size: 4rem; margin-bottom: 1rem;">💳</div>
                            <h1 style="font-size: 2.5rem; font-weight: 700; margin-bottom: 1rem;">Gerenciamento de Assinatura</h1>
                            <p style="font-size: 1.25rem; color: var(--text-secondary); max-width: 600px; margin: 0 auto;">
                                Desbloqueie todo o potencial do Irecê English com nossos planos premium!
                            </p>
                        </div>

                        <div class="stats-grid">
                            <div class="stat-card purple">
                                <div class="stat-info">
                                    <h3>Premium</h3>
                                    <p>Acesso Completo</p>
                                </div>
                                <div class="stat-icon">👑</div>
                            </div>
                            <div class="stat-card blue">
                                <div class="stat-info">
                                    <h3>1000+</h3>
                                    <p>Flashcards</p>
                                </div>
                                <div class="stat-icon">🃏</div>
                            </div>
                            <div class="stat-card green">
                                <div class="stat-info">
                                    <h3>500+</h3>
                                    <p>Frases</p>
                                </div>
                                <div class="stat-icon">💬</div>
                            </div>
                            <div class="stat-card pink">
                                <div class="stat-info">
                                    <h3>100+</h3>
                                    <p>Textos</p>
                                </div>
                                <div class="stat-icon">📚</div>
                            </div>
                        </div>

                        <div style="margin-bottom: 2rem;">
                            <h2 style="text-align: center; font-size: 2rem; font-weight: 700; margin-bottom: 1.5rem;">Escolha o Plano Ideal</h2>
                            
                            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; max-width: 1000px; margin: 0 auto;">
                                <!-- Mensal -->
                                <div class="card" style="text-align: center; position: relative;">
                                    <h3 style="font-size: 1.5rem; font-weight: 700; margin-bottom: 0.5rem;">Mensal</h3>
                                    <p style="color: var(--text-secondary); margin-bottom: 1rem;">Perfeito para começar</p>
                                    <div style="margin-bottom: 1.5rem;">
                                        <span style="font-size: 2.5rem; font-weight: 700;">R$ 49,99</span>
                                        <span style="color: var(--text-secondary);">/mês</span>
                                    </div>
                                    <button class="btn btn-secondary" style="width: 100%;" onclick="purchasePlan('Mensal')">
                                        Assinar Agora
                                    </button>
                                </div>

                                <!-- Trimestral -->
                                <div class="card" style="text-align: center; position: relative; border: 2px solid var(--primary);">
                                    <div style="position: absolute; top: -10px; left: 50%; transform: translateX(-50%); background: var(--primary); color: white; padding: 0.25rem 1rem; border-radius: 1rem; font-size: 0.875rem; font-weight: 600;">
                                        ⭐ Mais Popular
                                    </div>
                                    <div style="position: absolute; top: -10px; right: 1rem; background: var(--success); color: white; padding: 0.25rem 0.75rem; border-radius: 1rem; font-size: 0.75rem; font-weight: 600;">
                                        Economize 17%
                                    </div>
                                    <h3 style="font-size: 1.5rem; font-weight: 700; margin-bottom: 0.5rem; margin-top: 1rem;">Trimestral</h3>
                                    <p style="color: var(--text-secondary); margin-bottom: 1rem;">Mais popular</p>
                                    <div style="margin-bottom: 1.5rem;">
                                        <span style="font-size: 2.5rem; font-weight: 700;">R$ 127,47</span>
                                        <span style="color: var(--text-secondary);">/3 meses</span>
                                    </div>
                                    <button class="btn btn-primary" style="width: 100%;" onclick="purchasePlan('Trimestral')">
                                        Assinar Agora
                                    </button>
                                </div>

                                <!-- Anual -->
                                <div class="card" style="text-align: center; position: relative;">
                                    <div style="position: absolute; top: -10px; right: 1rem; background: var(--success); color: white; padding: 0.25rem 0.75rem; border-radius: 1rem; font-size: 0.75rem; font-weight: 600;">
                                        Economize 37%
                                    </div>
                                    <h3 style="font-size: 1.5rem; font-weight: 700; margin-bottom: 0.5rem;">Anual</h3>
                                    <p style="color: var(--text-secondary); margin-bottom: 1rem;">Melhor valor</p>
                                    <div style="margin-bottom: 1.5rem;">
                                        <span style="font-size: 2.5rem; font-weight: 700;">R$ 319,12</span>
                                        <span style="color: var(--text-secondary);">/ano</span>
                                    </div>
                                    <button class="btn" style="width: 100%; background: linear-gradient(135deg, var(--primary), var(--primary-light)); color: white;" onclick="purchasePlan('Anual')">
                                        Assinar Agora
                                    </button>
                                </div>
                            </div>
                        </div>

                        <div class="card">
                            <h3 style="font-size: 1.5rem; font-weight: 700; margin-bottom: 1rem;">Gerenciar Assinatura Atual</h3>
                            <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;">
                                <div>
                                    <p style="font-size: 1.125rem; font-weight: 600;">Plano Premium</p>
                                    <p style="color: var(--text-secondary);">R$ 49,99 por mês</p>
                                    <p style="font-size: 0.875rem; color: var(--text-secondary);">Próximo pagamento: 16/10/2025</p>
                                </div>
                                <div style="display: flex; gap: 0.75rem;">
                                    <button class="btn" style="background: var(--primary); color: white;">
                                        <i class="fas fa-file-invoice"></i> Ver Faturas
                                    </button>
                                    <button class="btn btn-danger" onclick="cancelSubscription()">
                                        <i class="fas fa-times"></i> Cancelar Plano
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </main>
            </div>

            <!-- Theme Toggle Button -->
            <button class="theme-toggle" onclick="toggleTheme()">
                <i class="fas fa-moon" id="theme-icon"></i>
            </button>
        </div>

        <!-- Admin Panel -->
        <div id="adminPanel" class="admin-panel hidden">
            <!-- Sidebar -->
            <div class="admin-sidebar">
                <div class="admin-header">
                    <h1 class="admin-title">Painel do Administrador</h1>
                    <p class="admin-subtitle">Sistema de Gestão Irecê English</p>
                </div>
                <ul class="admin-menu">
                    <li><a href="#" onclick="setAdminSection('dashboard')" class="active" id="menu-dashboard">
                        <i class="fas fa-tachometer-alt"></i> Dashboard
                    </a></li>
                    <li><a href="#" onclick="setAdminSection('users')" id="menu-users">
                        <i class="fas fa-users"></i> Usuários
                    </a></li>
                    <li><a href="#" onclick="setAdminSection('analytics')" id="menu-analytics">
                        <i class="fas fa-chart-bar"></i> Análises
                    </a></li>
                    <li><a href="#" onclick="setAdminSection('reports')" id="menu-reports">
                        <i class="fas fa-print"></i> Impressora
                    </a></li>
                    <li><a href="#" onclick="setAdminSection('settings')" id="menu-settings">
                        <i class="fas fa-cog"></i> Configurações Gerais do Painel
                    </a></li>
                    <li><a href="#" onclick="setAdminSection('customization')" id="menu-customization">
                        <i class="fas fa-palette"></i> Personalização Geral da Interface
                    </a></li>
                </ul>
            </div>

            <!-- Main Content -->
            <div class="admin-main">
                <!-- Top Bar -->
                <div class="admin-top-bar">
                    <h2 class="admin-page-title" id="pageTitle">Dashboard</h2>
                    <div class="admin-actions">
                        <button class="admin-btn secondary" onclick="showReports()">
                            <i class="fas fa-print"></i> Impressora
                        </button>
                        <button class="admin-btn primary" onclick="generateReport()">
                            <i class="fas fa-file-alt"></i> Relatório
                        </button>
                        <button class="admin-btn danger" onclick="adminLogout()">
                            <i class="fas fa-sign-out-alt"></i> Sair
                        </button>
                    </div>
                </div>

                <!-- Dashboard Content -->
                <div id="dashboardContent" class="fade-in">
                    <!-- Stats Cards -->
                    <div class="admin-stats">
                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Total de Usuários</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-users"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">1</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-arrow-up"></i> +0% este mês
                            </div>
                        </div>

                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Usuários Ativos</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-user-check"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">1</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-arrow-up"></i> +100% ativo
                            </div>
                        </div>

                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Top Usuário por Prática</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-trophy"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">55</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-star"></i> PAULO DUARTE
                            </div>
                        </div>

                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Controle Administrativo</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-shield-alt"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">100%</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-check-circle"></i> Sistema Operacional
                            </div>
                        </div>
                    </div>

                    <!-- Users Table -->
                    <div class="admin-table">
                        <div class="admin-table-header">
                            <h3 class="admin-table-title">Gestão de Usuários</h3>
                        </div>
                        <div class="admin-table-content">
                            <table>
                                <thead>
                                    <tr>
                                        <th>Nome</th>
                                        <th>Email</th>
                                        <th>Data de Registro</th>
                                        <th>Status</th>
                                        <th>Práticas</th>
                                        <th>Pagamento</th>
                                        <th>Ações</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr>
                                        <td><strong>PAULO DUARTE</strong></td>
                                        <td>paulotattooirece@hotmail.com</td>
                                        <td>16/09/2025</td>
                                        <td>
                                            <span class="status-indicator status-active">
                                                <i class="fas fa-circle"></i> Ativo
                                            </span>
                                        </td>
                                        <td><strong>55</strong></td>
                                        <td>
                                            <span class="payment-status payment-ok">
                                                <i class="fas fa-circle"></i> Em dia
                                            </span>
                                        </td>
                                        <td>
                                            <div class="action-buttons">
                                                <button class="btn-small btn-block" onclick="blockUser(1)">
                                                    <i class="fas fa-ban"></i> Bloquear
                                                </button>
                                                <button class="btn-small btn-unblock" onclick="unblockUser(1)" style="display: none;">
                                                    <i class="fas fa-check"></i> Liberar
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <!-- Users Content -->
                <div id="usersContent" class="hidden fade-in">
                    <div class="admin-table">
                        <div class="admin-table-header">
                            <h3 class="admin-table-title">Gerenciamento de Usuários</h3>
                        </div>
                        <div class="admin-table-content">
                            <table>
                                <thead>
                                    <tr>
                                        <th>ID</th>
                                        <th>Nome Completo</th>
                                        <th>Email</th>
                                        <th>Status da Conta</th>
                                        <th>Status do Pagamento</th>
                                        <th>Total de Práticas</th>
                                        <th>Controles</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr>
                                        <td>#001</td>
                                        <td><strong>PAULO DUARTE</strong></td>
                                        <td>paulotattooirece@hotmail.com</td>
                                        <td>
                                            <span class="status-indicator status-active">
                                                <i class="fas fa-circle"></i> Ativo
                                            </span>
                                        </td>
                                        <td>
                                            <span class="payment-status payment-ok">
                                                <i class="fas fa-circle"></i> Em dia
                                            </span>
                                        </td>
                                        <td><strong>55 práticas</strong></td>
                                        <td>
                                            <div class="action-buttons">
                                                <button class="btn-small btn-block" onclick="blockUser(1)">
                                                    <i class="fas fa-user-slash"></i> Bloquear Acesso
                                                </button>
                                                <button class="btn-small btn-unblock" onclick="unblockUser(1)" style="display: none;">
                                                    <i class="fas fa-user-check"></i> Liberar Acesso
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <!-- Analytics Content -->
                <div id="analyticsContent" class="hidden fade-in">
                    <div class="admin-stats">
                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Métricas de Engajamento</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-chart-line"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">85%</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-arrow-up"></i> Taxa de conclusão
                            </div>
                        </div>

                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Tempo Médio de Estudo</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-clock"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">25min</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-arrow-up"></i> Por sessão
                            </div>
                        </div>

                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Flashcards Dominados</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-brain"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">8/8</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-check"></i> 100% completo
                            </div>
                        </div>

                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Textos Lidos</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-book-open"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">2/4</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-arrow-up"></i> 50% progresso
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Reports Content -->
                <div id="reportsContent" class="hidden fade-in">
                    <div class="admin-stats">
                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Relatório Financeiro</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-dollar-sign"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">R$ 30</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-arrow-up"></i> Receita mensal
                            </div>
                            <button class="admin-btn primary" style="margin-top: 15px;" onclick="printFinancialReport()">
                                <i class="fas fa-print"></i> Imprimir Relatório Financeiro
                            </button>
                        </div>

                        <div class="admin-stat-card">
                            <div class="admin-stat-header">
                                <span class="admin-stat-title">Relatório de Frequência</span>
                                <div class="admin-stat-icon">
                                    <i class="fas fa-chart-bar"></i>
                                </div>
                            </div>
                            <div class="admin-stat-value">100%</div>
                            <div class="admin-stat-change">
                                <i class="fas fa-check"></i> Taxa de frequência
                            </div>
                            <button class="admin-btn primary" style="margin-top: 15px;" onclick="printFrequencyReport()">
                                <i class="fas fa-print"></i> Imprimir Relatório de Frequência
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Settings Content -->
                <div id="settingsContent" class="hidden fade-in">
                    <div class="admin-stat-card">
                        <h3 style="color: var(--admin-accent); margin-bottom: 20px;">
                            <i class="fas fa-cog"></i> Configurações Gerais do Painel
                        </h3>
                        <div class="form-group">
                            <label>Nome da Instituição:</label>
                            <input type="text" value="Irecê English" style="width: 100%; padding: 10px; border-radius: 8px; border: 1px solid #334155; background: var(--admin-bg-primary); color: var(--admin-text);">
                        </div>
                        <div class="form-group">
                            <label>Email de Contato:</label>
                            <input type="email" value="contato@ireceenglish.com" style="width: 100%; padding: 10px; border-radius: 8px; border: 1px solid #334155; background: var(--admin-bg-primary); color: var(--admin-text);">
                        </div>
                        <div class="form-group">
                            <label>Senha do Administrador:</label>
                            <input type="password" placeholder="fvykk08822" style="width: 100%; padding: 10px; border-radius: 8px; border: 1px solid #334155; background: var(--admin-bg-primary); color: var(--admin-text);">
                        </div>
                        <button class="admin-btn primary" onclick="saveSettings()">
                            <i class="fas fa-save"></i> Salvar Configurações
                        </button>
                    </div>
                </div>

                <!-- Customization Content -->
                <div id="customizationContent" class="hidden fade-in">
                    <div class="admin-stat-card">
                        <h3 style="color: var(--admin-accent); margin-bottom: 20px;">
                            <i class="fas fa-palette"></i> Personalização Geral da Interface
                        </h3>
                        <div class="form-group">
                            <label>Tema Principal:</label>
                            <select style="width: 100%; padding: 10px; border-radius: 8px; border: 1px solid #334155; background: var(--admin-bg-primary); color: var(--admin-text);">
                                <option value="dark-blue">Escuro Azul (Atual)</option>
                                <option value="dark-green">Escuro Verde</option>
                                <option value="dark-purple">Escuro Roxo</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Cor de Destaque:</label>
                            <input type="color" value="#00d4ff" style="width: 100%; padding: 10px; border-radius: 8px; border: 1px solid #334155; background: var(--admin-bg-primary);">
                        </div>
                        <div class="form-group">
                            <label>Logo da Instituição:</label>
                            <input type="file" accept="image/*" style="width: 100%; padding: 10px; border-radius: 8px; border: 1px solid #334155; background: var(--admin-bg-primary); color: var(--admin-text);">
                        </div>
                        <button class="admin-btn primary" onclick="saveCustomization()">
                            <i class="fas fa-save"></i> Aplicar Personalização
                        </button>
                    </div>
                </div>

                <!-- Footer -->
                <div class="admin-footer">
                    <p>&copy; 2025 Irecê English - Sistema de Gestão Educacional</p>
                    <p>Desenvolvido com tecnologia avançada para educação</p>
                </div>
            </div>
        </div>

        <!-- Admin Login Modal -->
        <div id="adminLoginModal" class="admin-modal hidden">
            <div class="admin-modal-content">
                <h2><i class="fas fa-shield-alt"></i> Login Administrativo</h2>
                <form onsubmit="handleAdminLogin(event)">
                    <div class="form-group">
                        <label for="adminPassword">Senha do Administrador:</label>
                        <input type="password" id="adminPassword" placeholder="Digite a senha..." required>
                    </div>
                    <div class="admin-modal-buttons">
                        <button type="button" class="btn-cancel" onclick="hideAdminLogin()">Cancelar</button>
                        <button type="submit" class="btn-login">Entrar</button>
                    </div>
                </form>
                <div style="text-align: center; margin-top: 20px;">
                    <a href="#" onclick="showPasswordRecovery()" style="color: var(--admin-accent); text-decoration: none; font-size: 14px;">
                        Esqueceu a senha?
                    </a>
                </div>
            </div>
        </div>

        <!-- Password Recovery Modal -->
        <div id="passwordRecoveryModal" class="admin-modal hidden">
            <div class="admin-modal-content">
                <h2><i class="fas fa-key"></i> Recuperar Senha</h2>
                <form onsubmit="handlePasswordRecovery(event)">
                    <div class="form-group">
                        <label for="recoveryEmail">Email do Administrador:</label>
                        <input type="email" id="recoveryEmail" placeholder="Digite seu email..." required>
                    </div>
                    <div class="admin-modal-buttons">
                        <button type="button" class="btn-cancel" onclick="hidePasswordRecovery()">Cancelar</button>
                        <button type="submit" class="btn-login">Enviar</button>
                    </div>
                </form>
            </div>
        </div>

        <!-- Student Modals -->
        <!-- Login Modal -->
        <div id="login-modal" class="modal hidden">
            <div class="modal-content">
                <div class="modal-header">
                    <div class="modal-icon" style="background: rgba(124, 58, 237, 0.1); color: var(--primary);">
                        <i class="fas fa-lock"></i>
                    </div>
                    <h2 class="modal-title">Fazer Login</h2>
                    <p class="modal-description">Entre na sua conta para continuar</p>
                </div>
                
                <form>
                    <div class="form-group">
                        <label class="form-label">E-mail:</label>
                        <input type="email" class="form-input" placeholder="seu@email.com">
                    </div>
                    
                    <div class="form-group">
                        <label class="form-label">Senha:</label>
                        <input type="password" class="form-input" placeholder="Digite sua senha">
                    </div>
                    
                    <a href="#" style="color: var(--primary); text-decoration: none; font-size: 0.875rem;">
                        Esqueci minha senha
                    </a>
                </form>
                
                <div class="modal-actions">
                    <button class="btn btn-secondary" onclick="hideModal('login-modal')">Cancelar</button>
                    <button class="btn btn-primary" onclick="login()">Entrar</button>
                </div>
                
                <div style="text-align: center; margin-top: 1rem;">
                    <p style="font-size: 0.875rem; color: var(--text-secondary);">
                        Não tem conta? 
                        <a href="#" style="color: var(--primary); text-decoration: none; font-weight: 500;">
                            Cadastre-se
                        </a>
                    </p>
                </div>
            </div>
        </div>

        <!-- Add Reading Modal -->
        <div id="add-reading-modal" class="modal hidden">
            <div class="modal-content" style="max-width: 600px;">
                <div class="modal-header">
                    <div class="modal-icon" style="background: rgba(124, 58, 237, 0.1); color: var(--primary);">
                        <i class="fas fa-plus"></i>
                    </div>
                    <h2 class="modal-title">Adicionar Novo Texto</h2>
                    <p class="modal-description">Adicione um novo texto de leitura</p>
                </div>
                
                <form>
                    <div class="form-group">
                        <label class="form-label">Título:</label>
                        <input type="text" class="form-input" placeholder="Ex: My Daily Routine">
                    </div>
                    
                    <div class="form-group">
                        <label class="form-label">Texto em Inglês:</label>
                        <textarea class="form-input form-textarea" placeholder="Ex: I wake up at 7 o'clock every morning..."></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label class="form-label">Tradução:</label>
                        <textarea class="form-input form-textarea" placeholder="Ex: Eu acordo às 7 horas todas as manhãs..."></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label class="form-label">Nível:</label>
                        <select class="form-input">
                            <option>Iniciante</option>
                            <option>Intermediário</option>
                            <option>Avançado</option>
                        </select>
                    </div>
                </form>
                
                <div class="modal-actions">
                    <button class="btn btn-secondary" onclick="hideModal('add-reading-modal')">Cancelar</button>
                    <button class="btn btn-primary" onclick="addReading()">Adicionar</button>
                </div>
            </div>
        </div>

        <!-- Add Verb Modal -->
        <div id="add-verb-modal" class="modal hidden">
            <div class="modal-content" style="max-width: 700px;">
                <div class="modal-header">
                    <div class="modal-icon" style="background: rgba(239, 68, 68, 0.1); color: var(--danger);">
                        <i class="fas fa-language"></i>
                    </div>
                    <h2 class="modal-title">Adicionar Novo Verbo</h2>
                    <p class="modal-description">Adicione um novo verbo com suas conjugações</p>
                </div>
                
                <form>
                    <div class="verb-form-group">
                        <label class="verb-form-label">Verbo em Inglês:</label>
                        <input type="text" class="verb-form-input" placeholder="Ex: to walk">
                    </div>
                    
                    <div class="verb-form-group">
                        <label class="verb-form-label">Tradução:</label>
                        <input type="text" class="verb-form-input" placeholder="Ex: caminhar">
                    </div>
                    
                    <div class="verb-form-group">
                        <label class="verb-form-label">Conjugações (Presente Simples):</label>
                        <div class="conjugation-inputs">
                            <div class="conjugation-input-group">
                                <span>I</span>
                                <input type="text" class="verb-form-input" placeholder="walk">
                                <span>→</span>
                                <input type="text" class="verb-form-input" placeholder="caminho">
                            </div>
                            <div class="conjugation-input-group">
                                <span>You</span>
                                <input type="text" class="verb-form-input" placeholder="walk">
                                <span>→</span>
                                <input type="text" class="verb-form-input" placeholder="caminha">
                            </div>
                            <div class="conjugation-input-group">
                                <span>He/She</span>
                                <input type="text" class="verb-form-input" placeholder="walks">
                                <span>→</span>
                                <input type="text" class="verb-form-input" placeholder="caminha">
                            </div>
                            <div class="conjugation-input-group">
                                <span>We</span>
                                <input type="text" class="verb-form-input" placeholder="walk">
                                <span>→</span>
                                <input type="text" class="verb-form-input" placeholder="caminhamos">
                            </div>
                            <div class="conjugation-input-group">
                                <span>They</span>
                                <input type="text" class="verb-form-input" placeholder="walk">
                                <span>→</span>
                                <input type="text" class="verb-form-input" placeholder="caminham">
                            </div>
                        </div>
                    </div>
                </form>
                
                <div class="modal-actions">
                    <button class="btn btn-secondary" onclick="hideModal('add-verb-modal')">Cancelar</button>
                    <button class="btn btn-primary" onclick="addVerb()">Adicionar Verbo</button>
                </div>
            </div>
        </div>

        <!-- Toast Notification -->
        <div id="toast" class="toast">
            <span id="toast-message"></span>
        </div>
    </div>

    <script>
        // Global variables
        let isDarkMode = false;
        let isAdminLoggedIn = false;
        let currentAudio = null;
        let currentView = 'welcome';
        let savedVerbs = [];

        // Admin Users Data
        let adminUsers = [
            {
                id: 1,
                name: 'PAULO DUARTE',
                email: 'paulotattooirece@hotmail.com',
                registrationDate: '16/09/2025',
                status: 'Ativo',
                practiceCount: 55,
                paymentStatus: 'Em dia',
                isBlocked: false
            }
        ];

        // Initialize app
        document.addEventListener('DOMContentLoaded', function() {
            showWelcomeScreen();
            console.log('Irecê English Dashboard carregado com sucesso!');
        });

        // Navigation Functions
        function showWelcomeScreen() {
            hideAllViews();
            document.getElementById('welcomeScreen').classList.remove('hidden');
            currentView = 'welcome';
        }

        function showStudentDashboard() {
            hideAllViews();
            document.getElementById('studentDashboard').classList.remove('hidden');
            showStudentSection('dashboard');
            currentView = 'student';
            showToast('Bem-vindo à área do estudante!');
        }

        function showAdminLogin() {
            document.getElementById('adminLoginModal').classList.remove('hidden');
        }

        function hideAdminLogin() {
            document.getElementById('adminLoginModal').classList.add('hidden');
            document.getElementById('adminPassword').value = '';
        }

        function showPasswordRecovery() {
            document.getElementById('adminLoginModal').classList.add('hidden');
            document.getElementById('passwordRecoveryModal').classList.remove('hidden');
        }

        function hidePasswordRecovery() {
            document.getElementById('passwordRecoveryModal').classList.add('hidden');
            document.getElementById('recoveryEmail').value = '';
        }

        function hideAllViews() {
            document.getElementById('welcomeScreen').classList.add('hidden');
            document.getElementById('studentDashboard').classList.add('hidden');
            document.getElementById('adminPanel').classList.add('hidden');
        }

        // Student Dashboard Functions
        function showStudentSection(sectionName) {
            // Hide all student sections
            const sections = document.querySelectorAll('#studentDashboard .section');
            sections.forEach(section => section.classList.add('hidden'));
            
            // Show selected section
            const targetSection = document.getElementById('student-' + sectionName + '-section');
            if (targetSection) {
                targetSection.classList.remove('hidden');
            }
            
            // Update navigation
            updateStudentNavigation(sectionName);
            
            // Show toast message
            const messages = {
                dashboard: 'Bem-vindo ao Dashboard do Irecê English.',
                flashcards: 'Seção de Flashcards carregada.',
                phrases: 'Seção de Frases carregada.',
                reading: 'Seção de Leitura carregada.',
                verbos: 'Seção de Verbos Mais Usados carregada.',
                subscription: 'Área de Assinatura carregada.',
                progress: 'Visualizando seu progresso.',
                achievements: 'Suas conquistas e medalhas.'
            };
            
            if (messages[sectionName]) {
                showToast(messages[sectionName]);
            }
        }

        function updateStudentNavigation(activeSection) {
            // Update header navigation
            const headerLinks = document.querySelectorAll('.nav-links a');
            headerLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('onclick') && link.getAttribute('onclick').includes(activeSection)) {
                    link.classList.add('active');
                }
            });
            
            // Update sidebar navigation
            const sidebarLinks = document.querySelectorAll('.sidebar-menu a');
            sidebarLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('onclick') && link.getAttribute('onclick').includes(activeSection)) {
                    link.classList.add('active');
                }
            });
        }

        // Admin Login Functions
        function handleAdminLogin(event) {
            event.preventDefault();
            const password = document.getElementById('adminPassword').value;
            
            if (password === 'fvykk08822') {
                hideAdminLogin();
                showAdminPanel();
                showNotification('Login realizado com sucesso!', 'success');
            } else {
                showNotification('Senha incorreta!', 'error');
            }
        }

        function handlePasswordRecovery(event) {
            event.preventDefault();
            const email = document.getElementById('recoveryEmail').value;
            
            hidePasswordRecovery();
            showNotification(`Instruções de recuperação enviadas para ${email}`, 'success');
        }

        // Admin Panel Functions
        function showAdminPanel() {
            hideAllViews();
            document.getElementById('adminPanel').classList.remove('hidden');
            setAdminSection('dashboard');
            currentView = 'admin';
            isAdminLoggedIn = true;
        }

        function setAdminSection(section) {
            // Hide all content sections
            const sections = ['dashboard', 'users', 'analytics', 'reports', 'settings', 'customization'];
            sections.forEach(s => {
                const element = document.getElementById(s + 'Content');
                if (element) element.classList.add('hidden');
                const menuItem = document.getElementById('menu-' + s);
                if (menuItem) menuItem.classList.remove('active');
            });

            // Show selected section
            const targetContent = document.getElementById(section + 'Content');
            if (targetContent) {
                targetContent.classList.remove('hidden');
            }
            
            const menuItem = document.getElementById('menu-' + section);
            if (menuItem) {
                menuItem.classList.add('active');
            }

            // Update page title
            const titles = {
                dashboard: 'Dashboard',
                users: 'Gerenciamento de Usuários',
                analytics: 'Análises e Métricas',
                reports: 'Relatórios e Impressão',
                settings: 'Configurações do Sistema',
                customization: 'Personalização da Interface'
            };
            const titleElement = document.getElementById('pageTitle');
            if (titleElement) {
                titleElement.textContent = titles[section] || 'Dashboard';
            }
        }

        // User Management Functions
        function blockUser(userId) {
            const user = adminUsers.find(u => u.id === userId);
            if (user) {
                user.status = 'Inativo';
                user.isBlocked = true;
                updateUserTable();
                showNotification(`Usuário ${user.name} foi bloqueado`, 'warning');
            }
        }

        function unblockUser(userId) {
            const user = adminUsers.find(u => u.id === userId);
            if (user) {
                user.status = 'Ativo';
                user.isBlocked = false;
                updateUserTable();
                showNotification(`Usuário ${user.name} foi desbloqueado`, 'success');
            }
        }

        function updateUserTable() {
            const user = adminUsers[0];
            const blockBtns = document.querySelectorAll('.btn-block');
            const unblockBtns = document.querySelectorAll('.btn-unblock');
            
            blockBtns.forEach(btn => {
                btn.style.display = user.isBlocked ? 'none' : 'inline-block';
            });
            
            unblockBtns.forEach(btn => {
                btn.style.display = user.isBlocked ? 'inline-block' : 'none';
            });
        }

        // Report Functions
        function showReports() {
            setAdminSection('reports');
        }

        function generateReport() {
            showNotification('Relatório geral sendo gerado...', 'info');
            setTimeout(() => {
                showNotification('Relatório gerado com sucesso!', 'success');
            }, 2000);
        }

        function printFinancialReport() {
            showNotification('Imprimindo relatório financeiro...', 'info');
            setTimeout(() => {
                showNotification('Relatório financeiro enviado para impressora', 'success');
            }, 1500);
        }

        function printFrequencyReport() {
            showNotification('Imprimindo relatório de frequência...', 'info');
            setTimeout(() => {
                showNotification('Relatório de frequência enviado para impressora', 'success');
            }, 1500);
        }

        // Settings Functions
        function saveSettings() {
            showNotification('Configurações salvas com sucesso!', 'success');
        }

        function saveCustomization() {
            showNotification('Personalização aplicada com sucesso!', 'success');
        }

        // Logout Functions
        function adminLogout() {
            if (confirm('Tem certeza que deseja sair do painel administrativo?')) {
                isAdminLoggedIn = false;
                showWelcomeScreen();
                showNotification('Logout realizado com sucesso!', 'info');
            }
        }

        // Audio functionality
        function playAudio(text) {
            if ('speechSynthesis' in window) {
                // Stop any current audio
                speechSynthesis.cancel();
                
                const utterance = new SpeechSynthesisUtterance(text);
                utterance.lang = 'en-US';
                utterance.rate = 0.8;
                utterance.pitch = 1;
                
                utterance.onstart = () => {
                    currentAudio = text;
                    showToast('🔊 Reproduzindo áudio');
                };
                
                utterance.onend = () => {
                    currentAudio = null;
                };
                
                speechSynthesis.speak(utterance);
            } else {
                showToast('Síntese de voz não suportada neste navegador', 'error');
            }
        }

        // Verbs Functions
        function toggleFavoriteVerb(button) {
            const isFavorite = button.textContent === '❤️';
            button.textContent = isFavorite ? '🤍' : '❤️';
            showToast(isFavorite ? 'Removido dos favoritos' : 'Adicionado aos favoritos');
        }

        function saveVerb(verbName) {
            if (!savedVerbs.includes(verbName)) {
                savedVerbs.push(verbName);
                showToast(`✅ Verbo "${verbName}" salvo com sucesso!`);
            } else {
                showToast(`ℹ️ Verbo "${verbName}" já está salvo`);
            }
        }

        function showVerbConjugations(verbName) {
            showToast(`📖 Mostrando mais conjugações de "${verbName}"`);
        }

        function showAddVerbModal() {
            showModal('add-verb-modal');
        }

        function addVerb() {
            showToast('✅ Novo verbo adicionado com sucesso!');
            hideModal('add-verb-modal');
        }

        // Favorites
        function toggleFavorite(button) {
            const isFavorite = button.textContent === '❤️';
            button.textContent = isFavorite ? '🤍' : '❤️';
            showToast(isFavorite ? 'Removido dos favoritos' : 'Adicionado aos favoritos');
        }

        // Translation toggle
        function toggleTranslation(elementId) {
            const element = document.getElementById(elementId);
            if (element) {
                const isHidden = element.classList.contains('hidden');
                element.classList.toggle('hidden');
                
                // Update button text
                const button = event.target.closest('button');
                if (button) {
                    const text = button.textContent;
                    if (isHidden) {
                        button.innerHTML = button.innerHTML.replace('Mostrar', 'Ocultar');
                    } else {
                        button.innerHTML = button.innerHTML.replace('Ocultar', 'Mostrar');
                    }
                }
            }
        }

        // Modal management
        function showModal(modalId) {
            const modal = document.getElementById(modalId);
            if (modal) {
                modal.classList.remove('hidden');
            }
        }

        function hideModal(modalId) {
            const modal = document.getElementById(modalId);
            if (modal) {
                modal.classList.add('hidden');
            }
        }

        function showUserLogin() {
            showModal('login-modal');
        }

        function showAddReadingModal() {
            showModal('add-reading-modal');
        }

        // Authentication
        function login() {
            showToast('✅ Login realizado com sucesso!');
            hideModal('login-modal');
        }

        // Reading management
        function addReading() {
            showToast('✅ Texto adicionado com sucesso!');
            hideModal('add-reading-modal');
        }

        // Subscription
        function purchasePlan(planType) {
            const mercadoPagoUrl = 'https://www.mercadopago.com.br/subscriptions/checkout?preapproval_plan_id=24d725a4f46947258c031a02d15c6ffd';
            
            showToast(`🛒 Redirecionando para o checkout do plano ${planType}...`);
            
            setTimeout(() => {
                window.open(mercadoPagoUrl, '_blank');
            }, 1500);
        }

        function cancelSubscription() {
            showToast('⏳ Cancelando assinatura...');
            setTimeout(() => {
                showToast('✅ Assinatura cancelada com sucesso!');
            }, 3000);
        }

        // Theme management
        function toggleTheme() {
            isDarkMode = !isDarkMode;
            document.body.classList.toggle('dark-mode', isDarkMode);
            
            const themeIcon = document.getElementById('theme-icon');
            if (themeIcon) {
                themeIcon.className = isDarkMode ? 'fas fa-sun' : 'fas fa-moon';
            }
            
            showToast(isDarkMode ? 'Tema escuro ativado!' : 'Tema claro ativado!');
        }

        // Toast notifications (Student)
        function showToast(message, type = 'success') {
            const toast = document.getElementById('toast');
            const toastMessage = document.getElementById('toast-message');
            
            if (toast && toastMessage) {
                toastMessage.textContent = message;
                toast.className = `toast ${type}`;
                toast.classList.add('show');
                
                setTimeout(() => {
                    toast.classList.remove('show');
                }, 3000);
            }
        }

        // Notification System (Admin)
        function showNotification(message, type = 'info') {
            const notification = document.createElement('div');
            notification.style.cssText = `
                position: fixed;
                top: 20px;
                right: 20px;
                padding: 15px 20px;
                border-radius: 10px;
                color: white;
                font-weight: 600;
                z-index: 10000;
                animation: slideInNotification 0.3s ease-out;
                max-width: 300px;
                box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
            `;

            const colors = {
                success: 'linear-gradient(135deg, #10b981 0%, #059669 100%)',
                error: 'linear-gradient(135deg, #ef4444 0%, #dc2626 100%)',
                warning: 'linear-gradient(135deg, #f59e0b 0%, #d97706 100%)',
                info: 'linear-gradient(135deg, #3b82f6 0%, #2563eb 100%)'
            };

            notification.style.background = colors[type] || colors.info;
            notification.textContent = message;

            document.body.appendChild(notification);

            setTimeout(() => {
                notification.style.animation = 'slideOutNotification 0.3s ease-in forwards';
                setTimeout(() => {
                    if (document.body.contains(notification)) {
                        document.body.removeChild(notification);
                    }
                }, 300);
            }, 3000);
        }

        // Close modals when clicking outside
        document.addEventListener('click', function(event) {
            if (event.target.classList.contains('modal') || event.target.classList.contains('admin-modal')) {
                event.target.classList.add('hidden');
            }
        });

        // Keyboard shortcuts
        document.addEventListener('keydown', function(event) {
            // ESC to close modals
            if (event.key === 'Escape') {
                const modals = document.querySelectorAll('.modal:not(.hidden), .admin-modal:not(.hidden)');
                modals.forEach(modal => modal.classList.add('hidden'));
            }
            
            // Ctrl+1-6 for quick navigation (only in student view)
            if (event.ctrlKey && currentView === 'student') {
                switch(event.key) {
                    case '1':
                        event.preventDefault();
                        showStudentSection('dashboard');
                        break;
                    case '2':
                        event.preventDefault();
                        showStudentSection('flashcards');
                        break;
                    case '3':
                        event.preventDefault();
                        showStudentSection('phrases');
                        break;
                    case '4':
                        event.preventDefault();
                        showStudentSection('reading');
                        break;
                    case '5':
                        event.preventDefault();
                        showStudentSection('verbos');
                        break;
                    case '6':
                        event.preventDefault();
                        showStudentSection('subscription');
                        break;
                }
            }
        });

        // Add CSS animations for notifications
        const style = document.createElement('style');
        style.textContent = `
            @keyframes slideInNotification {
                from { transform: translateX(100%); opacity: 0; }
                to { transform: translateX(0); opacity: 1; }
            }
            @keyframes slideOutNotification {
                from { transform: translateX(0); opacity: 1; }
                to { transform: translateX(100%); opacity: 0; }
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>
