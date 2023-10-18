footer {
    background-color: #333;
    color: #fff;
    padding: 20px 0;
}

.footer-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

.footer-logo img {
    width: 100px; /* Adjust the logo size as needed */
}

.footer-content ul {
    list-style: none;
    padding: 0;
}

.footer-content li {
    margin: 10px 0;
}

.footer-content a {
    color: #fff;
    text-decoration: none;
}

/* Media query for responsiveness */
@media (max-width: 768px) {
    .footer-container {
        flex-direction: column;
        text-align: center;
    }
    .footer-logo, .footer-content {
        width: 100%;
    }
}







