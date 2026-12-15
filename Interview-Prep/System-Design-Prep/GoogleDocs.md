
# Problem Statement
Design a collaborative document editor: many people open the same document and type into it at once, every keystroke shows up for the others within a moment, and everyone's screen converges to the identical text with no edit ever silently lost.

In scope: concurrent text editing, real-time propagation of edits, presence (cursors and selections), and reconnecting after being offline. Rich formatting beyond plain text, sharing permissions, and peer-to-peer editing without a server are variants, covered briefly at the end.


# Clarifying questions

Each answer fixes an assumption the design leans on.

One shared document edited concurrently, or file storage? The hard part is many cursors in one document at once, not storing bytes.
How many concurrent editors per document? A handful of active typists is the norm, not thousands.
Rich text and media, or plain text? Model plain-text insert and delete as the core; rich formatting is a variant.
Offline editing? Yes — a client may edit while disconnected and reconcile on reconnect.
Permissions and sharing? Access-control lists gate who can open a document, but that's orthogonal to this design.
How strong must convergence be? Non-negotiable — every editor must end at the identical document, with no lost keystroke.
