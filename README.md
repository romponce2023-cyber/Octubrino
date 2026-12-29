html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OCTUBRINO | Asistente Virtual</title>

<style>
* {
    box-sizing: border-box;
    font-family: 'Segoe UI', Arial, sans-serif;
}

body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background:
        radial-gradient(circle at top left, #166534, transparent 40%),
        radial-gradient(circle at bottom right, #14532d, transparent 40%),
        #071b12;
    padding: 15px;
}

.chat {
    width: 430px;
    max-width: 100%;
    height: 650px;
    max-height: 92vh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    border-radius: 24px;
    background: #f8faf9;
    box-shadow: 0 15px 60px #0008;
    border: 1px solid #4ade8055;
}

.header {
    padding: 20px;
    display: flex;
    align-items: center;
    gap: 13px;
    color: white;
    background: linear-gradient(135deg, #14532d, #166534, #15803d);
}

.avatar {
    width: 52px;
    height: 52px;
    flex-shrink: 0;
    display: grid;
    place-items: center;
    background: #dcfce7;
    color: #14532d;
    border-radius: 16px;
    font-size: 28px;
}

.header h2 {
    margin: 0;
    font-size: 21px;
    letter-spacing: 1px;
}

.header small {
    color: #bbf7d0;
    font-size: 12px;
}

.status {
    margin-left: auto;
    font-size: 11px;
    color: #dcfce7;
}

.status::before {
    content: "";
    display: inline-block;
    width: 8px;
    height: 8px;
    background: #4ade80;
    border-radius: 50%;
    margin-right: 5px;
}

.welcome {
    padding: 12px;
    text-align: center;
    background: #ecfdf5;
    color: #166534;
    font-size: 12px;
    border-bottom: 1px solid #d1fae5;
}

#messages {
    flex: 1;
    overflow-y: auto;
    padding: 15px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    background: #f8faf9;
}

.message {
    padding: 11px 14px;
    max-width: 90%;
    border-radius: 16px;
    line-height: 1.45;
    font-size: 14px;
    overflow-wrap: anywhere;
    white-space: normal;
    animation: appear .25s ease;
}

.bot {
    align-self: flex-start;
    color: #1f2937;
    background: #e5f5e9;
    border-bottom-left-radius: 4px;
}

.user {
    align-self: flex-end;
    color: white;
    background: linear-gradient(135deg, #15803d, #166534);
    border-bottom-right-radius: 4px;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(8px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

#typing {
    padding: 7px 18px;
    color: #15803d;
    font-size: 12px;
    background: #f8faf9;
}

form {
    display: flex;
    gap: 9px;
    padding: 14px;
    background: white;
    border-top: 1px solid #dcfce7;
}

input {
    flex: 1;
    min-width: 0;
    padding: 13px 16px;
    border: 1px solid #bbf7d0;
    border-radius: 25px;
    outline: none;
    font-size: 14px;
}

input:focus {
    border-color: #16a34a;
    box-shadow: 0 0 0 3px #16a34a18;
}

button {
    border: none;
    border-radius: 25px;
    padding: 0 19px;
    background: #15803d;
    color: white;
    font-weight: bold;
    cursor: pointer;
    transition: .2s;
}

button:hover {
    background: #166534;
    transform: scale(1.04);
}

button:disabled {
    opacity: .5;
    cursor: wait;
}

.footer {
    text-align: center;
    padding: 9px;
    color: #64748b;
    background: white;
    font-size: 10px;
}

/* DISEÑO RESPONSIVO */
@media (max-width: 768px) {
    body {
        padding: 8px;
    }

    .chat {
        width: 100%;
        height: 95vh;
        max-height: 95vh;
        border-radius: 18px;
    }

    .header {
        padding: 15px;
    }

    .header h2 {
        font-size: 19px;
    }

    #messages {
        padding: 12px;
    }
}

@media (max-width: 480px) {
    body {
        padding: 0;
    }

    .chat {
        width: 100%;
        height: 100dvh;
        max-height: 100dvh;
        border-radius: 0;
        border: none;
    }

    .avatar {
        width: 45px;
        height: 45px;
        font-size: 24px;
    }

    .message {
        max-width: 95%;
        font-size: 14px;
    }

    form {
        padding: 10px;
        gap: 7px;
    }

    input {
        padding: 12px;
        font-size: 14px;
    }

    button {
        padding: 0 14px;
        font-size: 13px;
    }

    .welcome {
        font-size: 11px;
    }
}
</style>
</head>

<body>

<div class="chat">

    <div class="header">
        <div class="avatar">🤖</div>

        <div>
            <h2>OCTUBRINO</h2>
            <small>Asistente Virtual Escolar</small>
        </div>

        <div class="status">En línea</div>
    </div>

    <div class="welcome">
        UNIDAD EDUCATIVA FISCAL 15 DE OCTUBRE
    </div>

    <div id="messages" aria-live="polite">
        <div class="message bot">
            ¡Hola! 👋💚 Soy OCTUBRINO, tu asistente virtual de la Unidad Educativa Fiscal 15 de Octubre. Estoy aquí para ayudarte con información sobre nuestro colegio. ¿En qué puedo ayudarte hoy?
        </div>
    </div>

    <div id="typing" hidden>Octubrino está escribiendo...</div>

    <form id="chatForm">
        <input
            id="messageInput"
            type="text"
            placeholder="Escribe tu mensaje..."
            autocomplete="off"
            required
        >
        <button id="sendButton" type="submit">Enviar ➤</button>
    </form>

    <div class="footer">
        © 2026 OCTUBRINO · Unidad Educativa Fiscal 15 de Octubre
    </div>

</div>

<script>

const WEBHOOK_URL =
    "https://romestudia01.app.n8n.cloud/webhook/5515aef9-e108-473b-bdee-72e2c5caa1c9";

const messages = document.getElementById("messages");
const form = document.getElementById("chatForm");
const input = document.getElementById("messageInput");
const typing = document.getElementById("typing");
const button = document.getElementById("sendButton");

const sessionId = crypto.randomUUID();

function addMessage(text, type) {
    const div = document.createElement("div");
    div.className = "message " + type;
    div.textContent = text;

    messages.appendChild(div);
    messages.scrollTop = messages.scrollHeight;
}

form.addEventListener("submit", async (event) => {
    event.preventDefault();

    const message = input.value.trim();

    if (!message || button.disabled) return;

    addMessage(message, "user");

    input.value = "";
    button.disabled = true;
    typing.hidden = false;

    try {
        const response = await fetch(WEBHOOK_URL, {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                message: message,
                sessionId: sessionId
            })
        });

        if (!response.ok) {
            throw new Error("Error HTTP: " + response.status);
        }

        const raw = await response.text();
        let data;

        try {
            data = JSON.parse(raw);
        } catch {
            data = raw;
        }

        if (Array.isArray(data)) {
            data = data[0];
        }

        const reply = typeof data === "string"
            ? data
            : data?.output ??
              data?.response ??
              data?.text ??
              data?.message;

        addMessage(
            typeof reply === "string" && reply.trim()
                ? reply
                : "No se recibió una respuesta válida del chatbot.",
            "bot"
        );

    } catch (error) {
        console.error(error);

        addMessage(
            "No pude conectarme con el servidor. Intenta nuevamente.",
            "bot"
        );

    } finally {
        typing.hidden = true;
        button.disabled = false;
        input.focus();
    }
});

</script>

</body>
</html>
