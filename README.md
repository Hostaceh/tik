<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Struktur Organisasi Lab TIK - SMAN 1 Darusalam</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .org-card {
            transition: all 0.3s ease;
        }
        .org-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .connector-line {
            background: linear-gradient(90deg, #3B82F6, #1D4ED8);
        }
        .fade-in {
            animation: fadeIn 0.6s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .signature-section {
            background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
        }
        @media print {
            body { background: white !important; }
            .no-print { display: none !important; }
        }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-indigo-100 min-h-screen p-6">
    <div class="max-w-6xl mx-auto">
        <!-- Header -->
        <div class="text-center mb-12 fade-in">
            <div class="bg-white rounded-2xl shadow-lg p-8 mb-8">
                <div class="flex items-center justify-center mb-4">
                    <div class="w-16 h-16 bg-blue-600 rounded-full flex items-center justify-center mr-4">
                        <svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M10.394 2.08a1 1 0 00-.788 0l-7 3a1 1 0 000 1.84L5.25 8.051a.999.999 0 01.356-.257l4-1.714a1 1 0 11.788 1.838L7.667 9.088l1.94.831a1 1 0 00.787 0l7-3a1 1 0 000-1.838l-7-3z"/>
                        </svg>
                    </div>
                    <div>
                        <h1 class="text-4xl font-bold text-gray-800 mb-2">STRUKTUR ORGANISASI</h1>
                        <h2 class="text-2xl font-semibold text-blue-600 mb-2">LABORATORIUM TIK</h2>
                        <h3 class="text-xl text-gray-600">SMA NEGERI 1 DARUSALAM</h3>
                    </div>
                </div>
                <div class="mt-4 w-24 h-1 bg-gradient-to-r from-blue-500 to-indigo-600 mx-auto rounded-full"></div>
            </div>
        </div>

        <!-- Kepala Sekolah -->
        <div class="flex justify-center mb-8 fade-in">
            <div class="org-card bg-gradient-to-r from-red-500 to-red-600 text-white rounded-xl shadow-lg p-6 max-w-sm cursor-pointer">
                <div class="text-center">
                    <div class="w-16 h-16 bg-white bg-opacity-20 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M10 9a3 3 0 100-6 3 3 0 000 6zm-7 9a7 7 0 1114 0H3z" clip-rule="evenodd"/>
                        </svg>
                    </div>
                    <h3 class="text-lg font-bold mb-2">KEPALA SEKOLAH</h3>
                    <h4 class="text-base font-semibold mb-1">Dra. Husna Husen, M.Pd</h4>
                    <p class="text-sm opacity-90">NIP. 01</p>
                </div>
            </div>
        </div>

        <!-- Connector Line -->
        <div class="flex justify-center mb-8">
            <div class="w-1 h-12 connector-line rounded-full"></div>
        </div>

        <!-- Kepala Lab TIK -->
        <div class="flex justify-center mb-8 fade-in">
            <div class="org-card bg-gradient-to-r from-blue-500 to-blue-600 text-white rounded-xl shadow-lg p-6 max-w-sm cursor-pointer">
                <div class="text-center">
                    <div class="w-16 h-16 bg-white bg-opacity-20 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"/>
                        </svg>
                    </div>
                    <h3 class="text-lg font-bold mb-2">KEPALA LABORATORIUM TIK</h3>
                    <h4 class="text-base font-semibold mb-1">Aprilandi, S.Pd</h4>
                    <p class="text-sm opacity-90">NIP. -</p>
                </div>
            </div>
        </div>

        <!-- Connector Lines -->
        <div class="flex justify-center mb-8">
            <div class="flex items-center">
                <div class="w-1 h-8 connector-line rounded-full"></div>
            </div>
        </div>
        <div class="flex justify-center mb-8">
            <div class="w-80 h-1 connector-line rounded-full"></div>
        </div>

        <!-- Staff Level -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8 fade-in">
            <!-- Teknisi Lab -->
            <div class="org-card bg-gradient-to-r from-green-500 to-green-600 text-white rounded-xl shadow-lg p-6 cursor-pointer">
                <div class="text-center">
                    <div class="w-14 h-14 bg-white bg-opacity-20 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M11.49 3.17c-.38-1.56-2.6-1.56-2.98 0a1.532 1.532 0 01-2.286.948c-1.372-.836-2.942.734-2.106 2.106.54.886.061 2.042-.947 2.287-1.561.379-1.561 2.6 0 2.978a1.532 1.532 0 01.947 2.287c-.836 1.372.734 2.942 2.106 2.106a1.532 1.532 0 012.287.947c.379 1.561 2.6 1.561 2.978 0a1.533 1.533 0 012.287-.947c1.372.836 2.942-.734 2.106-2.106a1.533 1.533 0 01.947-2.287c1.561-.379 1.561-2.6 0-2.978a1.532 1.532 0 01-.947-2.287c.836-1.372-.734-2.942-2.106-2.106a1.532 1.532 0 01-2.287-.947zM10 13a3 3 0 100-6 3 3 0 000 6z" clip-rule="evenodd"/>
                        </svg>
                    </div>
                    <h3 class="text-base font-bold mb-2">TEKNISI</h3>
                    <h4 class="text-base font-semibold mb-1">Musa Alhuda</h4>
                </div>
            </div>

            <!-- Proktor -->
            <div class="org-card bg-gradient-to-r from-purple-500 to-purple-600 text-white rounded-xl shadow-lg p-6 cursor-pointer">
                <div class="text-center">
                    <div class="w-14 h-14 bg-white bg-opacity-20 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                    </div>
                    <h3 class="text-base font-bold mb-2">PROKTOR</h3>
                    <h4 class="text-base font-semibold mb-1">Lisnah M. Nur, S.Pd</h4>
                </div>
            </div>
        </div>

        <!-- Connector Lines for Lower Level -->
        <div class="flex justify-center mb-8">
            <div class="w-1 h-8 connector-line rounded-full"></div>
        </div>
        <div class="flex justify-center mb-8">
            <div class="w-64 h-1 connector-line rounded-full"></div>
        </div>

        <!-- Dewan Guru & Peserta Didik -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8 fade-in">
            <!-- Dewan Guru -->
            <div class="org-card bg-gradient-to-r from-orange-500 to-orange-600 text-white rounded-xl shadow-lg p-6 cursor-pointer">
                <div class="text-center">
                    <div class="w-14 h-14 bg-white bg-opacity-20 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M13 6a3 3 0 11-6 0 3 3 0 016 0zM18 8a2 2 0 11-4 0 2 2 0 014 0zM14 15a4 4 0 00-8 0v3h8v-3z"/>
                        </svg>
                    </div>
                    <h3 class="text-lg font-bold mb-1">DEWAN GURU</h3>
                    <p class="text-sm opacity-90">Tim Pengajar TIK</p>
                </div>
            </div>

            <!-- Peserta Didik -->
            <div class="org-card bg-gradient-to-r from-teal-500 to-teal-600 text-white rounded-xl shadow-lg p-6 cursor-pointer">
                <div class="text-center">
                    <div class="w-14 h-14 bg-white bg-opacity-20 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M10.394 2.08a1 1 0 00-.788 0l-7 3a1 1 0 000 1.84L5.25 8.051a.999.999 0 01.356-.257l4-1.714a1 1 0 11.788 1.838L7.667 9.088l1.94.831a1 1 0 00.787 0l7-3a1 1 0 000-1.838l-7-3z"/>
                        </svg>
                    </div>
                    <h3 class="text-lg font-bold mb-1">PESERTA DIDIK</h3>
                    <p class="text-sm opacity-90">Pengguna Laboratorium</p>
                </div>
            </div>
        </div>



        <!-- Signature Section -->
        <div class="signature-section rounded-xl shadow-lg p-8 mb-8 fade-in">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <!-- Kepala Lab Signature -->
                <div class="text-center">
                    <p class="text-gray-700 font-medium mb-2">Kepala Laboratorium TIK</p>
                    <div class="h-20 mb-2"></div>
                    <div class="border-t-2 border-gray-400 pt-2">
                        <p class="font-bold text-gray-800">Aprilandi, S.Pd</p>
                        <p class="text-sm text-gray-600">NIP. -</p>
                    </div>
                </div>

                <!-- Kepala Sekolah Signature -->
                <div class="text-center">
                    <p class="text-gray-700 font-medium mb-2">Mengetahui,</p>
                    <p class="text-gray-700 font-medium mb-2">Kepala Sekolah</p>
                    <div class="h-16 mb-2"></div>
                    <div class="border-t-2 border-gray-400 pt-2">
                        <p class="font-bold text-gray-800">Dra. Husna Husen, M.Pd</p>
                        <p class="text-sm text-gray-600">NIP. 01</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Print Button -->
        <div class="text-center no-print">
            <button onclick="window.print()" class="bg-green-500 hover:bg-green-600 text-white px-6 py-3 rounded-lg font-semibold transition-colors">
                🖨️ Cetak Struktur Organisasi
            </button>
        </div>
    </div>

    <script>
        // Function to load data from Google Sheets
        async function loadSpreadsheetData() {
            const loadingDiv = document.getElementById('spreadsheet-data');
            loadingDiv.innerHTML = '<p class="text-center py-4 text-blue-600">⏳ Memuat data...</p>';
            
            try {
                const response = await fetch('https://docs.google.com/spreadsheets/d/e/2PACX-1vSI7DpUkalEIRnBSwhhuegybhqUAteUpQsDNmtB1XC8JXk-GHERLEyYpxlRcneMW8oBUXLgnv-2CwI9/pub?output=csv');
                const csvText = await response.text();
                
                // Parse CSV data
                const rows = csvText.split('\n').map(row => row.split(','));
                const headers = rows[0];
                
                let tableHTML = '<div class="overflow-x-auto"><table class="min-w-full bg-white border border-gray-200 rounded-lg">';
                tableHTML += '<thead class="bg-gray-50"><tr>';
                
                headers.forEach(header => {
                    tableHTML += `<th class="px-4 py-2 text-left text-sm font-semibold text-gray-700 border-b">${header.trim()}</th>`;
                });
                
                tableHTML += '</tr></thead><tbody>';
                
                for (let i = 1; i < rows.length && i < 11; i++) { // Limit to 10 rows
                    if (rows[i].length > 1) {
                        tableHTML += '<tr class="hover:bg-gray-50">';
                        rows[i].forEach(cell => {
                            tableHTML += `<td class="px-4 py-2 text-sm text-gray-600 border-b">${cell.trim()}</td>`;
                        });
                        tableHTML += '</tr>';
                    }
                }
                
                tableHTML += '</tbody></table></div>';
                tableHTML += '<p class="text-xs text-gray-500 mt-2 text-center">Data diambil dari Google Sheets - Menampilkan maksimal 10 baris pertama</p>';
                
                loadingDiv.innerHTML = tableHTML;
                
            } catch (error) {
                loadingDiv.innerHTML = '<p class="text-center py-4 text-red-600">❌ Gagal memuat data. Pastikan link Google Sheets dapat diakses publik.</p>';
                console.error('Error loading spreadsheet data:', error);
            }
        }

        // Add click interactions for each position
        document.querySelectorAll('.org-card').forEach(card => {
            card.addEventListener('click', function() {
                const title = this.querySelector('h3').textContent;
                const name = this.querySelector('h4') ? this.querySelector('h4').textContent : '';
                const description = this.querySelector('p').textContent;
                
                // Create a modal
                const modal = document.createElement('div');
                modal.className = 'fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50';
                modal.innerHTML = `
                    <div class="bg-white rounded-xl p-8 max-w-md mx-4 transform transition-all">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">${title}</h3>
                        ${name ? `<h4 class="text-lg font-semibold text-blue-600 mb-2">${name}</h4>` : ''}
                        <p class="text-gray-600 mb-4">${description}</p>
                        <p class="text-sm text-gray-500 mb-4">Bagian dari struktur organisasi Laboratorium TIK SMA Negeri 1 Darusalam</p>
                        <button onclick="this.parentElement.parentElement.remove()" class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg transition-colors">
                            Tutup
                        </button>
                    </div>
                `;
                
                document.body.appendChild(modal);
                
                // Close modal when clicking outside
                modal.addEventListener('click', function(e) {
                    if (e.target === modal) {
                        modal.remove();
                    }
                });
            });
        });

        // Add staggered animation to cards
        const cards = document.querySelectorAll('.org-card');
        cards.forEach((card, index) => {
            card.style.animationDelay = `${index * 0.1}s`;
            card.classList.add('fade-in');
        });

        // Auto-load data on page load
        window.addEventListener('load', function() {
            setTimeout(loadSpreadsheetData, 1000);
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'980666de24f56141',t:'MTc1ODA4OTAyMS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
