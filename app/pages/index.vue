<template>
  <div class="flex h-dvh flex-col-reverse md:flex-row">
    <!-- Note list -->
    <aside class="rail">
      <div class="rail-head hidden md:block">
        <h1 v-gsap.splitText.chars.stagger.from="{ opacity: 0, y: 80 }" class="wordmark">Notes</h1>
      </div>

      <div class="rail-actions">
        <button class="btn" @click="newNote">
          <Icon name="lucide:plus" size="16" />
          New note
        </button>
        <button class="btn btn-danger" @click="deleteNote">
          <Icon name="lucide:trash-2" size="16" />
          Delete
        </button>
      </div>

      <ul class="rail-list">
        <li v-if="displayNotes.length === 0" class="rail-empty">
          No notes yet. Select New note to start writing.
        </li>
        <li v-for="note in displayNotes" :key="note.id">
          <button
            class="row"
            :aria-current="selectedNotes.includes(note.id)"
            @click="note.id !== -1 ? toggleNote(note) : undefined"
          >
            <span class="row-title">{{ note?.title || 'Untitled' }}</span>
            <span class="row-meta">
              <template v-if="note.id === -1">
                <span>Unsaved</span>
              </template>
              <template v-else>
                <NuxtTime
                  :datetime="note?.updatedAt"
                  relative
                  numeric="auto"
                  relative-style="long"
                />
                <NuxtTime
                  :datetime="note?.updatedAt"
                  hour="2-digit"
                  minute="2-digit"
                  locale="en-US"
                />
              </template>
            </span>
          </button>
        </li>
      </ul>
    </aside>

    <!-- Editor -->
    <main class="stage">
      <div class="stage-bar">
        <button class="btn btn-solid" @click="saveNote">
          <Icon name="lucide:send" size="16" :class="{ 'animate-send': isSending }" />
          Save
        </button>
        <button class="btn" @click="handleLogout">
          <Icon name="lucide:log-out" size="16" />
          Log out
        </button>
      </div>

      <ClientOnly>
        <div class="sheet">
          <TipTapEditor
            ref="editorRef"
            :initial-content="currentNoteContent"
            :note-id="currentNoteId ?? undefined"
            @contentUpdate="handleContentUpdate"
          />
        </div>
      </ClientOnly>
    </main>
  </div>
</template>

<script setup lang="ts">
const { open: openModal } = useModal()

interface Note {
  title: string
  id: number
  content: string
  userId: number
  createdAt: string
  updatedAt: string
}

const notes = ref<Note[]>([])
const activeNote = ref<Note | null>(null)
const currentNoteId = ref<number | null>(null)
const currentNoteContent = ref('')
const editorRef = ref(null)
const currentContent = ref({ html: '', text: '' })
const isSending = ref(false)
const selectedNotes = ref<number[]>([])
const isCreatingNew = ref(false)

const { logout, user } = useAuth()

onMounted(async () => {
  await loadNotes()
})

// load note from server
const loadNotes = async () => {
  try {
    const res = await $fetch('/api/notes')
    if (res?.success && res?.notes) {
      notes.value = res.notes
    }
  } catch (error) {
    console.error('Error loading notes:', error)
  }
}

//toggle note selection for deletion
const toggleNote = (note: Note) => {
  const index = selectedNotes.value.indexOf(note.id)
  if (index > -1) {
    // already selected, remove from selection and clear editor if it's the active note
    selectedNotes.value = []
    currentNoteId.value = null
    currentNoteContent.value = ''
    currentContent.value = { html: '', text: '' }
    activeNote.value = null
  } else {
    // mark as selected
    selectedNotes.value = [note.id]

    // load note into editor
    loadNote(note)
  }
}

// load selected note content into editor
const loadNote = (note: Note) => {
  // clear any selections when loading a note for editing
  activeNote.value = note.id ? note : null
  currentNoteId.value = note.id
  currentNoteContent.value = note.content
  currentContent.value = {
    html: note.content,
    text: note.content
  }
}

const handleLogout = async () => {
  await logout()
}

// handle content update from TipTapEditor
const handleContentUpdate = (content: { html: string; text: string }) => {
  currentContent.value = content
}

const saveNote = async () => {
  // check if content is empty
  const emptyContent = currentContent.value.text?.trim() || ''
  const htmlContent = currentContent.value.html?.trim() || ''

  const isEmptyHtml = !htmlContent || htmlContent === '<p></p>' || htmlContent === ''
  const isEmptyText = !emptyContent || emptyContent === ''

  if (isEmptyHtml && isEmptyText) {
    openModal({
      title: 'Empty Note',
      message: 'Cannot save an empty note. Please add some content before saving.'
    })
    return
  }

  //animation trigger
  isSending.value = true

  try {
    // extract title from first 30 chars
    const title = currentContent.value.text.substring(0, 30) || 'Untitled'

    // send content to server, if currentNoteId exists, update note, otherwise create new note
    const res = await $fetch('/api/notes', {
      method: 'POST',
      body: {
        content: currentContent.value.html,
        id: currentNoteId.value,
        title: title
      }
    })
    if (res?.success) {
      await loadNotes()

      //clear draft note state
      isCreatingNew.value = false

      // update currentNoteId if new note
      if (!currentNoteId.value && res.note?.id) {
        currentNoteId.value = res.note.id
        selectedNotes.value = [res.note.id]
      }

      // reset animation
      setTimeout(() => {
        isSending.value = false
      }, 950)
      openModal({
        title: 'Save Successful',
        message: 'Note saved successfully!'
      })
    } else {
      isSending.value = false
      openModal({
        title: 'Save Failed',
        message: 'Failed to save note.'
      })
    }
  } catch (error) {
    console.error('Error saving note:', error)
    isSending.value = false
    openModal({
      title: 'Error Occured',
      message: 'An error occurred while saving the note.'
    })
  }
}

// create a new note
const newNote = () => {
  // clear selections and editor
  selectedNotes.value = [-1]

  // mark as creating new note to trigger draft note in sidebar
  isCreatingNew.value = true

  //clear editor
  activeNote.value = null
  currentNoteId.value = null
  currentNoteContent.value = ''
  currentContent.value = { html: '', text: '' }

  //clear editor content and focus
  if (editorRef.value) {
    editorRef.value.clearContent()
  }
}

const displayNotes = computed(() => {
  if (isCreatingNew.value) {
    // add draft note at top
    const draftNote: Note = {
      id: -1, // temporary ID for draft
      title: currentContent.value.text.substring(0, 30) || 'type new note...',
      content: currentContent.value.html || '',
      userId: user.value?.id || 0,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    }
    return [draftNote, ...notes.value]
  }
  return notes.value
})

const deleteNote = async () => {
  // if notes are selected, delete them all
  if (selectedNotes.value.length > 0) {
    const count = selectedNotes.value.length

    openModal({
      title: 'Confirm Deletion',
      message: 'Are you sure you want to delete this note?',
      confirmText: 'Delete',
      action: async () => {
        try {
          await Promise.all(
            selectedNotes.value.map((id) => $fetch(`/api/notes/${id}`, { method: 'DELETE' }))
          )

          if (currentNoteId.value && selectedNotes.value.includes(currentNoteId.value)) {
            editorRef.value?.clearContent()
            currentNoteId.value = null
            currentNoteContent.value = ''
            currentContent.value = { html: '', text: '' }
          }
          selectedNotes.value = []
          await loadNotes()

          // success message
          openModal({
            title: 'Success',
            message: 'Note successfully deleted!'
          })
        } catch (error) {
          console.error('Error:', error)
          selectedNotes.value = []
          openModal({
            title: 'Error',
            message: 'Failed to delete notes. Please try again.'
          })
        }
      }
    })
    return
  }

  // delete current note
  if (!currentNoteId.value) {
    openModal({
      title: 'No Note Selected',
      message: 'Please select a note to delete.'
    })
    return
  }

  openModal({
    title: 'Delete Note',
    message: 'Are you sure you want to delete this note?',
    confirmText: 'Delete',
    action: async () => {
      try {
        await $fetch(`/api/notes/${currentNoteId.value}`, { method: 'DELETE' })
        editorRef.value?.clearContent()
        currentNoteId.value = null
        currentNoteContent.value = ''
        currentContent.value = { html: '', text: '' }
        await loadNotes()

        openModal({
          title: 'Success',
          message: 'Note deleted successfully!'
        })
      } catch (error) {
        console.error('Error:', error)
        openModal({
          title: 'Error',
          message: 'Failed to delete note. Please try again.'
        })
      }
    }
  })
}
</script>
