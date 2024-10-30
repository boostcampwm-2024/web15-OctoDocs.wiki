# Novel

Novel은  `Tiptab`에 노션의 `command`, `bubble` 기능을 추가한 라이브러리이다.

Novel 패키지에는 스타일이 포함되어 있지 않다. Tiptap의 사용자 지정 구성 및 컴포넌트 모음일 뿐이다.

> [`Tiptab`](https://tiptap.dev/docs/editor/getting-started/overview) : Wysiwyg기반 에디터인 [`ProseMirror`](https://prosemirror.net/)에 에디터 내부 컨텐츠 조작 기능을 제공해주는 라이브러리이다.


> Wysiwyg(위즈윅, what you see is what you get) : 사용자가 보는 것이 그대로 최종 산물에 나타나도록 하는 유저 인터페이스 
> Wysiwyg 에디터: 편집 상태인데 최종 산물이 보이는 에디터

<br/>

**살펴보면 좋은 링크**
- [`홈페이지`](https://novel.sh/)
- [`사용 예시 깃허브 링크`](https://github.com/steven-tey/novel/tree/main/examples/novel-tailwind)
- [`사용 예시의 에디터 깃허브 링크`](https://github.com/steven-tey/novel/blob/main/examples/novel-tailwind/src/components/editor/advanced-editor.tsx)


<br/><br/>

## Novel 에디터 사용법

### 기본 HTML 요소 스타일 변경

Novel의 extensions인 `StarterKit`에서 설정하고, EditorContent의 extension 프로퍼티에 추가하면 된다.

```tsx
import { cx } from "class-variance-authority";

const starterKit = StarterKit.configure({
  bulletList: {
    HTMLAttributes: {
      class: cx("list-disc list-outside leading-3 -mt-2"),
    },
  },
  orderedList: {
    HTMLAttributes: {
      class: cx("list-decimal list-outside leading-3 -mt-2"),
    },
  },
  listItem: {
    HTMLAttributes: {
      class: cx("leading-normal -mb-2"),
    },
  },
  blockquote: {
    HTMLAttributes: {
      class: cx("border-l-4 border-primary"),
    },
  }
  ...
});

```

[예시 보러가기](https://github.com/steven-tey/novel/blob/ecdb5d2ff5d3e6ab5f5af95b5a81de3ab4e8a0e9/examples/novel-tailwind/src/components/editor/extensions.ts#L65-L105)

<br/>

### EditorBubble

![Bubble](https://github.com/user-attachments/assets/8b6e2e6f-5a4d-4671-8ec0-5a0101e68b58)

드래그한 텍스트를 커스텀할 수 있는 툴바이다. 

```tsx
// https://github.com/steven-tey/novel/blob/ecdb5d2ff5d3e6ab5f5af95b5a81de3ab4e8a0e9/examples/novel-tailwind/src/components/editor/advanced-editor.tsx#L84-L103
import { NodeSelector } from "./selectors/node-selector";
import { LinkSelector } from "./selectors/link-selector";
import { ColorSelector } from "./selectors/color-selector";

<EditorBubble
  tippyOptions={{
    placement: "top",
  }}
  className="flex w-fit max-w-[90vw] overflow-hidden rounded-md border border-muted bg-background shadow-xl"
>
  <Separator orientation="vertical" />
  <NodeSelector open={openNode} onOpenChange={setOpenNode} />
  <Separator orientation="vertical" />

  <LinkSelector open={openLink} onOpenChange={setOpenLink} />
  <Separator orientation="vertical" />
  <TextButtons />
  <Separator orientation="vertical" />
  <ColorSelector open={openColor} onOpenChange={setOpenColor} />
</EditorBubble>
```

<br/>

### EditorCommand

![command PNG](https://github.com/user-attachments/assets/cb9c5ff2-2bfe-451d-9a41-bbac6fdbb24f)

노션에서 `/` 를 입력하면 나오는 단축키 기능이다.

```tsx
// https://github.com/steven-tey/novel/blob/main/examples/novel-tailwind/src/components/editor/slash-command.tsx
export const suggestionItems = createSuggestionItems([
  {
    title: "Send Feedback",
    description: "Let us know how we can improve.",
    icon: <MessageSquarePlus size={18} />,
    command: ({ editor, range }) => {
      editor.chain().focus().deleteRange(range).run();
      window.open("/feedback", "_blank");
    },
  },
  {
    title: "Text",
    description: "Just start typing with plain text.",
    searchTerms: ["p", "paragraph"],
    icon: <Text size={18} />,
    command: ({ editor, range }) => {
      editor
        .chain()
        .focus()
        .deleteRange(range)
        .toggleNode("paragraph", "paragraph")
        .run();
    },
  },
  ...
)

// https://github.com/steven-tey/novel/blob/ecdb5d2ff5d3e6ab5f5af95b5a81de3ab4e8a0e9/examples/novel-tailwind/src/components/editor/advanced-editor.tsx#L62C9-L81C31
<EditorCommandList>
  {suggestionItems.map((item) => (
    <EditorCommandItem
      value={item.title}
      onCommand={(val) => item.command?.(val)}
      className={`flex w-full items-center space-x-2 rounded-md px-2 py-1 text-left text-sm hover:bg-accent aria-selected:bg-accent `}
      key={item.title}
    >
      <div className="flex h-10 w-10 items-center justify-center rounded-md border border-muted bg-background">
        {item.icon}
      </div>
      <div>
        <p className="font-medium">{item.title}</p>
        <p className="text-xs text-muted-foreground">{item.description}</p>
      </div>
    </EditorCommandItem>
  ))}
</EditorCommandList>;
```
<br/><br/>


## 수정해야 할 문제?

- Block 단위의 DND가 잘 안된다.   
![1 PNG](https://github.com/user-attachments/assets/890e11ba-071b-4ee5-95e4-abf923b39730)

네모 박스와 같은 drag-handler를 따로 추가해야할듯

<br/><br/>

## TMI 링크
- [Tiptap의 DropCursor 기능](https://github.com/ProseMirror/prosemirror-dropcursor/blob/master/src/dropcursor.ts)

