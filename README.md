<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <title>OCR Struk Transfer</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <!-- Tailwind CSS via CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- React & ReactDOM via CDN -->
    <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <!-- Tesseract.js -->
    <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
    <!-- jsPDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.2/jspdf.umd.min.js"></script>
  </head>
  <body class="bg-gray-100">
    <div id="root"></div>

    <script type="text/babel">
      const { useState } = React;
      const { jsPDF } = window.jspdf;

      function App() {
        const [image, setImage] = useState(null);
        const [loading, setLoading] = useState(false);
        const [data, setData] = useState(null);

        const handleUpload = (e) => {
          setImage(URL.createObjectURL(e.target.files[0]));
          setData(null);
        };

        const handleOCR = async () => {
          if (!image) return;
          setLoading(true);

          const { data: { text } } = await Tesseract.recognize(image, "ind+eng");

          // Parsing sederhana
          const nominal = text.match(/Rp\s?[0-9.,]+/)?.[0] || "-";
          const penerima = text.match(/Sri Mulyaning[s|S]ih/)?.[0] || "Penerima";
          const pengirim = text.match(/Agus Hermawan/)?.[0] || "Pengirim";
          const rekening = text.match(/\d{9,}/)?.[0] || "XXXXXXXX";
          const noTransaksi = text.match(/FT[0-9A-Z]+/)?.[0] || "FTXXXXXX";

          setData({
            tanggal: new Date().toLocaleString(),
            nominal,
            penerima,
            pengirim,
            rekening,
            noTransaksi,
          });

          setLoading(false);
        };

        const handlePDF = () => {
          if (!data) return;
          const doc = new jsPDF();

          doc.setFontSize(16);
          doc.text("BYOND by BSI", 20, 20);
          doc.setFontSize(14);
          doc.text("Transaksi Berhasil", 20, 35);

          doc.setFontSize(12);
          doc.text(`Tanggal: ${data.tanggal}`, 20, 50);
          doc.text(`Nominal: ${data.nominal}`, 20, 60);
          doc.text(`Penerima: ${data.penerima}`, 20, 70);
          doc.text(`Pengirim: ${data.pengirim}`, 20, 80);
          doc.text(`Rekening: ${data.rekening}`, 20, 90);
          doc.text(`No Transaksi: ${data.noTransaksi}`, 20, 100);

          doc.save("struk.pdf");
        };

        return (
          <div className="min-h-screen bg-gray-100 p-6 flex flex-col items-center">
            <h1 className="text-2xl font-bold mb-4">Cetak Struk Transfer</h1>

            <input type="file" accept="image/*" onChange={handleUpload} />
            {image && (
              <img
                src={image}
                alt="preview"
                className="mt-4 max-h-60 border rounded shadow"
              />
            )}

            <button
              onClick={handleOCR}
              disabled={!image || loading}
              className="mt-4 px-4 py-2 bg-blue-600 text-white rounded shadow"
            >
              {loading ? "Memproses..." : "Scan Gambar"}
            </button>

            {data && (
              <div className="mt-6 w-full max-w-md bg-white p-4 shadow rounded text-left">
                <h2 className="font-bold text-lg mb-2">Preview Struk</h2>
                <p><b>Tanggal:</b> {data.tanggal}</p>
                <p><b>Nominal:</b> {data.nominal}</p>
                <p><b>Penerima:</b> {data.penerima}</p>
                <p><b>Pengirim:</b> {data.pengirim}</p>
                <p><b>Rekening:</b> {data.rekening}</p>
                <p><b>No Transaksi:</b> {data.noTransaksi}</p>

                <button
                  onClick={handlePDF}
                  className="mt-4 px-4 py-2 bg-green-600 text-white rounded shadow"
                >
                  Cetak PDF
                </button>
              </div>
            )}
          </div>
        );
      }

      ReactDOM.createRoot(document.getElementById("root")).render(<App />);
    </script>
  </body>
</html>
