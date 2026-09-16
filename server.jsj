const http = require("http");
const fs = require("fs");
const path = require("path");

const host = "0.0.0.0";
const port = Number(process.env.PORT) || 3000;
const indexPath = path.join(__dirname, "index.html");

const server = http.createServer((request, response) => {
    if (request.method === "GET" && request.url === "/api/server-time") {
        const now = new Date();
        response.writeHead(200, {
            "Content-Type": "application/json; charset=utf-8",
            "Cache-Control": "no-store"
        });
        response.end(JSON.stringify({
            timestamp: now.getTime(),
            iso: now.toISOString()
        }));
        return;
    }

    if (request.method === "GET" && (request.url === "/" || request.url === "/index.html")) {
        fs.createReadStream(indexPath).on("error", () => {
            response.writeHead(500, { "Content-Type": "text/plain; charset=utf-8" });
            response.end("تعذر تحميل الصفحة");
        }).pipe(response);
        return;
    }

    response.writeHead(404, { "Content-Type": "text/plain; charset=utf-8" });
    response.end("غير موجود");
});

server.listen(port, host, () => {
    console.log(`Report server is running at http://${host}:${port}`);
});
